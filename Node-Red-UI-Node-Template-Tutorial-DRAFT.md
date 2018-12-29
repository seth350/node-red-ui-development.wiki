# Introduction
In this Wiki, we will discuss how to properly create your first working custom UI Node for the Node-Red dashboard.
We will discuss in as much detail as possible the necessary bits of code that are required when building a UI Node.

For the sake of examples, we will call our custom UI Node that we will be creating here `myLittleUiNode`

Our UI Node will need two core files:
* A Javascript file, `myLittleUiNode.js`
* An HTML file, `myLittleUiNode.html`

Other files you may see mentioned else where are the `package.json`, `README.md`, and `LICENSE`. While these will be needed later when you publish your custom node, we won't go over them just now.

# The HTML File
The HTML file will contain some Javascript and some HTML. The Javascript will be used to set the parameters of our `myLittleUiNode`. The HTML is used to build the node editor inside the flow editor. The node editor is displayed when you double click on a node in the flow.

To begin, we will need to insert the following lines of code into an empty `.html` file.
We are going to step through the code a few lines at a time and 
```
<script type="text/javascript">
    RED.nodes.registerType('myLittleUiNode',{
```
These lines are going to register our UI node into Node-Red with the name of our node.

Next, we will need to enter the configuration for our node.
The following configurations are required when creating our node.
* category: Where the node belongs. In our case, it will be `dashboard`.
* color: The color of the node in the the flow editor.

```
<script type="text/javascript">
    RED.nodes.registerType('myLittleUiNode',{
        category: 'dashboard',
        color: 'rgb( 63, 173, 181)',
```

# The Javascript File
...............