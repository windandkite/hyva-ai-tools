---
name: wk-hyva-theme-reset
description: Create a Hyvä child theme in a Magento 2 project that removes some of the opinionated tailwind classes added in the default Hyvä theme. This skill should be used when the user wants to create a new Hyvä child theme, set up a custom theme based on Hyvä, or initialize a new frontend theme directory structure. Trigger phrases include "create hyva child theme with class reset", "new hyva theme with class reset", "setup child theme with class reset", "create custom theme with class reset", "initialize theme with class reset".
requires: hyva-child-theme
---

# Hyvä Child Theme Reset Creator

This skill creates a complete Hyvä child theme with the proper directory structure, configuration files, and Tailwind CSS build setup as well as some tailwind classes stripped out from default.


## Workflow

### Step 1: Create a new child theme
1. Create new hyvä child theme using `hyva-child-theme` skill

### Step 2: Copy across layout XML files with opinionated classes added
1. Scan through parent theme, `vendor/hyva-themes/magento2-default-theme` or `vendor/hyva-themes/magento2-default-theme-csp`. If neither is the parent theme, check the parent of the parent theme. Keep checking till one of these is found.
2. Recursively find all layout/*.xml files.
3. For each file:
    - Identify any <block> or <referenceBlock> node where:
        - `name="page.main.title"` 
        - AND the node defines an argument with `name=css_classes`
4. Check the value of `css_classes`
    - If any classes contain `text-` mark the file for processing
5. For each file marked
    - Copy the file to the newly created child theme
        - Preserve the full relative directory structure
    - Modify the copied file
        - Inside <body> node remove all nodes except the <block> or <referenceBlock> `name="page.main.title"`
        - If `page.main.title` block node is <block> change to <referenceBlock> 
        - Remove all <update handle="..."/> nodes anywhere in the file
    - In the `page.main.title` block:
        - Update the css_classes attribute:
            - Remove all classes that contain `text-`
            - Preserve all other classes

### Step 3: Copy across template files with opinionated classes added            
1. Scan through parent theme, `vendor/hyva-themes/magento2-default-theme` or `vendor/hyva-themes/magento2-default-theme-csp`. If neither are parent theme, check the parent of the parent theme. Keep checking till one of these is found.
2. Recursively find all templates/*.phtml files.
3. For each file:
    - Identify any heading tags:
        - `h1`,`h2`,`h3`,`h4`,`h5`, and `h6` 
        - AND `class` attribute is used
4. Check the value of `class`
    - If any classes contain `text-` mark the file for processing
5. For each file marked
    - Copy the file to the newly created child theme
        - Preserve the full relative directory structure
    - Modify the copied file
        - For each heading tag with a class attribute in the file:
        - Update the class attribute:
            - Remove all classes that contain `text-`
            - Preserve all other classes
            - Remove the class attribute if now empty