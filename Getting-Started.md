# Butter

Butter is a tool for building website UI toolkits.

## Quick Start

Globally install the Butter CLI:
```sh
npm install -g brkfst-butter-cli
```

Change directory to the folder where you want to install Butter:
```sh
cd /Development/Butter
```

Run the Butter-CLI `install` command:
```sh
butter install
```
> You will be prompted for an optional username and password which can be used to secure Butter with [Basic Authentication](https://developer.mozilla.org/en-US/docs/Web/HTTP/Authentication). If you do not wish to secure your butter URL simply press enter/return and skip the prompts. 

Launch Butter by running the Butter-CLI `launch` command:
```sh
butter launch
```

Butter should now be running in your browser and watching for changes to your toolkit files. The default url is: 
`http://localhost:3000`

## Atomic Thinking
Atomic design is a methodology composed of five distinct stages working together to create interface design systems in a more deliberate and hierarchical manner. 

### 5 Stages of Atomic Design
![atoms, molecules, organisms, templates, pages](http://daigofuji.github.io/abcd-digipub-2014/img/atomic-web-design.gif)

#### Atoms
Atoms serve as the foundational building blocks that comprise all our user interfaces. These atoms include basic HTML elements like form labels, inputs, buttons, and others that can’t be broken down any further without ceasing to be functional.

##### Creating an Atom
Run the Butter-CLI `create` command and follow the prompts.
```sh
butter create atom
```
Alternatively you can skip the prompts by specifying flags with the create command
```sh
butter create atom --name button-primary --group button --dna btn-primary --style button-primary
```
When the command above executes three things will happen:
1. A new `~/src/materials/` file will be created: `button-primary.html` with some starter code. 
2. A new `~/src/views/` file will be created: `button.html` with code that adds your element group to the Butter menu.
3. A new `~/src/assets/toolkit/styles/themes/default/` file will be created: `_button-primary.scss` and included in your theme's `_style.scss`. 

> If any of the files already exist, they will be skipped.
> The theme in this case: **default**, can be changed by setting the Butter config value for theme: `butter set --key theme --value "my-theme"`

#### Molecules
Molecules are relatively simple groups of UI elements functioning together as a unit. For example, a form label, search input, and button can join together to create a search form molecule.

##### Creating a Molecule
Using the Butter-CLI to generate a molecule is the same as creating an atom except use the 'molecule' keyword. 
```sh
butter create molecule
```

#### Organisms
Organisms are relatively complex UI components composed of groups of molecules and/or atoms and/or other organisms. These organisms form distinct sections of an interface.

##### Creating an Organism
Using the Butter-CLI to generate an organism is the same as creating an atom or molecule except use the 'organism' keyword.
```sh
butter create organism
```

#### Templates
Templates are page-level objects that place components into a layout. An important characteristic of templates is that they focus on the page’s underlying content structure rather than the page’s final content.

##### Creating a Template
Using the Butter-CLI to create a template is similar to creating an atom, molecule, or organism except use the 'template' keyword and don't worry about setting the _group_ as all templates will be grouped under the 'Templates' section of the menu. 
```sh
butter create template
```

#### Pages
Pages are specific instances of templates that show what a UI looks like with real representative content in place.

In addition to demonstrating the final interface as your users will see it, pages are essential for testing the effectiveness of the underlying design system. It is at the page stage that we’re able to take a look at how all those patterns hold up when real content is applied to the design system. Does everything look great and function as it should? If the answer is no, then we can loop back and modify our molecules, organisms, and templates to better address our content’s needs.

Butter does not have a mechanism for displaying pages as we have found that having content in the toolkit leads to a host of problems with delivering the toolkit as living documentation. Instead, we've created a means to add links to the Butter menu which can lead to actual pages where a templates are is being used. 

##### Creating a Page Link
Run the Butter-CLI `page` command and follow the prompts:

```sh
butter page
```

Alternatively you can skip the prompts by specifing the `--label` and `--url` flags:
```sh
butter page --label "Home Page" --url "http://www.mysite.com/index.html"
```

