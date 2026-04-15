# Hyvä Convert Zeplin Design Tokens

## Description
Convert Zeplin design token exports into a format compatible with Hyvä Theme.

---

## Input
A Zeplin JSON export file in the theme Tailwind directory, typically containing:
- `colors`
- `text_styles`
- `spacing` (optional)
- other metadata fields

---

## Output
- Keep the source file unchanged.
- Create or replace `design.tokens.json` in the same Tailwind directory.
- Output must follow the exact schema and rules below.

If `design.tokens.json` already exists, ask whether to replace or to create one with a different name.

---

## Non-Negotiable Output Contract

1. Keep source file unchanged.
2. Always write output to `web/tailwind/design.tokens.json`.
3. Output must contain these top-level keys in this order:
   - `color`
   - `backgroundColor`
   - `borderColor`
   - `textColor`
   - `fontSize`
   - `fontFamily`
   - `fontWeight`
   - `lineHeight` (omit only if empty)
   - `letterSpacing` (omit only if empty)
   - `text`
4. Do NOT create a top-level `colors` object.
5. `text.*.*` must reference top-level groups directly with CSS variables:
   - `var(--color-*)`
   - `var(--text-color-*)`
   - `var(--background-color-*)`
   - `var(--border-color-*)`
   - `var(--font-size-*)`
   - `var(--line-height-*)`
6. Use CSS variable strings (e.g. `var(--...)`) inside `text`.
7. All color values must be `oklch(...)`.
8. All token names must be kebab-case.
9. Collision rule: append `-2`, `-3`, etc. deterministically.

---

## Conversion Rules

### 1. Colors
Convert `input.colors` into grouped DTCG-like color token groups:
- `color`
- `backgroundColor`
- `borderColor`
- `textColor`

Classification rules by source key prefix:
- `backgroundcolor*` -> `backgroundColor`
- `bordercolor*` -> `borderColor`
- `textcolor*` -> `textColor`
- everything else -> `color`

Name normalization:
- Convert to kebab-case.
- Remove prefix words from names: `color`, `colours`, `border`, `text`, `bg`, `background`.
- Keep semantic remainder (e.g. `primary-darker`, `secondary-lighter`).
Value conversion:
- Convert every `rgb(r, g, b)` to `oklch(...)`.
- Keep output format:
  - `"$value": "oklch(...)"`
  - `"$type": "<group-name>"`
Deduplication:
- If normalized names collide within the same group, append `-2`, `-3`, etc.

Example:
Input:
`{
  "colors": {
    "colors-color-primary": {
      "value": "rgb(83, 108, 139)",
      "metadata": {
        "source": {
          "project": {
            "id": "66c5a960108cda61f47ca6",
            "name": "Design Project Name",
            "platform": "web"
          }
        },
        "resource": {
          "id": "678676350bf27210764cacad",
          "type": "Color"
        }
      }
    },
    "bordercolor-border-container": {
      "value": "rgb(240, 240, 240)",
      "metadata": {
        "source": {
          "project": {
            "id": "66c5a960108cda61f47ca6",
            "name": "Design Project Name",
            "platform": "web"
          }
        },
        "resource": {
          "id": "67867636c74108057d736746",
          "type": "Color"
        }
      }
    },
    "backgroundcolor-bg-secondary-darker": {
      "value": "rgb(44, 44, 44)",
      "metadata": {
        "source": {
          "project": {
            "id": "66c5a960108cda61f47ca6",
            "name": "Design Project Name",
            "platform": "web"
          }
        },
        "resource": {
          "id": "6786763937d754af58ad8632",
          "type": "Color"
        }
      }
    },
    "textcolor-text-white": {
      "value": "rgb(255, 255, 255)",
      "metadata": {
        "source": {
          "project": {
            "id": "66c5a960108cda61f47ca6",
            "name": "Design Project Name",
            "platform": "web"
          }
        },
        "resource": {
          "id": "678676377711ae2ded674231",
          "type": "Color"
        }
      }
    },
  }
}`

Output:
`{
    "color": {
        "primary": {
            "$value": "oklch(0.45, 0.200, 267.1)",
            "$type": "color"
        },
    },
    "backgroundColor": {
        "secondary-darker": {
            "$value": "oklch(29.00, 0.000, 90.0)",
            "$type": "backgroundColor"
        }
    },
    "borderColor" {
        "container": {
            "$value": "oklch(96.00, 0.000, 90.0)",
            "$type": "borderColor"
        }
    },
    "textColor" {
        "white": {
            "$value": "oklch(1.00, 0.000, 180.0)",
            "$type": "textColor"
        }
    }
}`

---

### 2. Text Styles
Convert input.text_styles into:

- fontSize
- fontFamily
- fontWeight
- lineHeight (if present)
- letterSpacing (if present)
- text

#### 2.1 Primitive token extraction
For each style:

- font.size -> fontSize (convert px string to rem value)
- font.family -> fontFamily (string)
- font.weight -> fontWeight (number)
- line_height -> lineHeight (convert px string to rem value)
- letter_spacing -> letterSpacing (px string)
- Deduplicate primitive values globally.

Reuse existing primitive token key if value already exists.
If new key collides, append -2, -3, etc.

#### 2.2 Color mapping in text styles
When style color is a Zeplin reference:

- Input form: {$colors.<source-color-key>.value}
- Resolve <source-color-key> to the normalized color token created in Rule 1
- Write direct references as css variables:
    - var(--text-color-secondary-darker)
    - var(--color--primary)
    - etc.

When style color is inline rgb(...):
- Convert to oklch(...).
- Create/reuse a token in textColor named inline, then inline-2, etc.

#### 2.3 textStyles composition
Each entry in text must use references as css variables only:
- fontSize: var(--font-size-<key>)
- fontFamily: var(--font-family-<key>)
- fontWeight: var(--font-weight-<key>) (if present)
- lineHeight: var(--line-height.<key>) (if present)
- letterSpacing: var(--letter-spacing.<key>) (if present)
- color: direct css variable color group reference

Example:
Input:
`{
    "text_styles": {    
        "base": {
            "value": {
                "font": {
                    "family": "GillSans",
                    "size": 16,
                    "weight": 300,
                    "stretch": 1
                },
                "line_height": 20,
                "color": "{$colors.textcolor-text-secondary-darker.value}"
            },
            "metadata": {
                "source": {
                    "project": {
                        "id": "66c5a960108cda61f47ca6",
                        "name": "Design Project Name",
                        "platform": "web"
                    }
                },
                "resource": {
                    "id": "6786752a42564aff0760e13c",
                    "type": "TextStyle"
                }
            }
        },
        "lg": {
            "value": {
                "font": {
                    "family": "QuestaGrande",
                    "size": 53,
                    "weight": 700,
                    "stretch": 1
                },
                "line_height": 60,
                "color": "{$colors.textcolor-text-secondary-darker.value}"
            },
            "metadata": {
                "source": {
                    "project": {
                    "id": "66c5a960108cda61f47ca6",
                    "name": "Design Project Name",
                    "platform": "web"
                    }
                },
                "resource": {
                    "id": "6786752a188dbec8eda3a794",
                    "type": "TextStyle"
                }
            }
        },
        "2xl": {
            "value": {
                "font": {
                    "family": "QuestaGrande",
                    "size": 36,
                    "weight": 700,
                    "stretch": 1
                },
                "color": "{$colors.colors-color-secondary-darker.value}"
            },
            "metadata": {
                "source": {
                    "project": {
                        "id": "66c5a960108cda61f47ca6",
                        "name": "Design Project Name",
                        "platform": "web"
                    }
                },
                "resource": {
                    "id": "6786752aa46942c7878b4d27",
                    "type": "TextStyle"
                }
            }
        },
        "xl": {
            "value": {
                "font": {
                    "family": "QuestaGrande",
                    "size": 18,
                    "weight": 700,
                    "stretch": 1
                },
                "color": "{$colors.colors-color-secondary-darker.value}"
            },
            "metadata": {
                "source": {
                    "project": {
                        "id": "66c5a960108cda61f47ca6",
                        "name": "Design Project Name",
                        "platform": "web"
                    }
                },
                "resource": {
                    "id": "6786752bcf56981e17bb2ec4",
                    "type": "TextStyle"
                }
            }
        },
    }
}`

Output:
`{
    "color": {
        "secondary-darker": {
            "$value": "oklch(0.2931 0.0000 89.9)",
            "$type": "color"
        },
    },
    "textColour": {
        "secondary-darker": {
            "$value": "oklch(0.2931 0.0000 89.9)",
            "$type": "color"
        },
    }
    "fontSize": {
        "base": "16px",
        "lg": "53px",
        "2xl": "36px",
        "xl": "18px"
    },
    "fontFamily": {
        "sans": "GillSans",
        "serif-display": "QuestaGrande"
    },
    "fontWeight": {
        "light": 300,
        "bold": 700
    },
    "lineHeight": {
        "base": "20px",
        "lg": "60px"
    },
    "text": {
        "base": {
        "fontSize": "var(--font-size-base)",
        "fontFamily": "var(--font-family-sans)",
        "fontWeight": "var(--font-weight-light)",
        "lineHeight": "var(--line-height-base)",
        "color": "var(--text-color-secondary-darker)"
    },
    "lg": {
        "fontSize": "var(--font-size-lg)",
        "fontFamily": "var(--font-family-serif-display)",
        "fontWeight": "var(--font-weight-bold)",
        "lineHeight": "var(--line-height-lg)",
        "color": "var(--text-color-secondary-darker)"
    },
    "2xl": {
        "fontSize": "var(--fontSize--2xl)",
        "fontFamily": "var(--font-family-serif-display)",
        "fontWeight": "var(--font-weight-bold)",
        "color": "var(--color-secondary-darker)"
    },
    "xl": {
        "fontSize": "var(--font-size--xl)",
        "fontFamily": "var(--font-family-serif-display)",
        "fontWeight": "var(--font-weight-bold)",
        "color": "var(--color-secondary-darker)"
        }
    }
}`

---

## Validation Checklist (must pass)
- JSON is valid.
- Source file unchanged.
- No rgb( remains in output.
- No top-level colors key exists.
- Every reference is a css variable:
- No linter/JSON parse errors.