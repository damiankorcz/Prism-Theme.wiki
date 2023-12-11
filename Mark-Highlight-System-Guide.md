# 🤔 What is the Mark Highlight System?
Obsidian doesn't have a native highlighting option (mostly due to staying compliant with the markdown standard). As a result, Prism implements this feature utilising the HTML `<mark>` tags which once encapsulating your text allows it to be styled.

# 🖍️ Using Mark Highlights
Here is an example showcasing a simple use case for the Mark Highlights, highlighting some text in Red:

```html
<mark class="red">This highlighted text is Red</mark>
```

Resulting in the following styling:

![Red Mark Highlight with the Border and Filled style](https://user-images.githubusercontent.com/7290097/205725595-e152f3b1-6f31-48be-a289-dba33adaa6c1.png)


You can change the `red` class for any of the following colours:
- `grey` / `Grey`
- `red` / `Red`
- `orange` / `Orange`
- `yellow` / `Yellow`
- `green` / `Green`
- `mint` / `Mint`
- `cyan` / `Cyan`
- `blue` / `Blue`
- `purple` / `Purple`
- `pink` / `Pink`

In Style Settings under `Prism Theme -> Editor -> Mark Highlight -> Light Theme OR Dark Theme`, you can customise the Default Style used for the highlights.

Here is how each option looks:

| Default | Border | Filled | Border and Filled |
|:-:|:-:|:-:|:-:|
| ![Mark Highlight using Default Style Option](https://user-images.githubusercontent.com/7290097/205716961-c7aaa159-8a58-4b39-b8f2-465411e2138a.png) | ![Mark Highlight using Border Style Option](https://user-images.githubusercontent.com/7290097/205717104-1d377aea-8687-4137-bdbc-78ad2c8a9f77.png) | ![Mark Highlight using Filled Style Option](https://user-images.githubusercontent.com/7290097/205717018-13f1cc2f-d387-434a-99c9-660562b97321.png) | ![Mark Highlight using Border and Filled Style Option](https://user-images.githubusercontent.com/7290097/205717156-b5c56789-0714-4943-8c2e-adebdd8bdddd.png) |

You will also find an option to disable the text colour. Makes highlights use the default Editor text colour instead.

Here is how it looks when using the `Default` Text Color Preset option for each Style option again:

| Default | Border | Filled | Border and Filled |
|:-:|:-:|:-:|:-:|
| ![Mark Highlight using Default Style Option and Default Text Color Preset](https://user-images.githubusercontent.com/7290097/205719547-f51081c6-b173-4a89-ac7c-2bd933925b12.png) | ![Mark Highlight using Border Style Option and Default Text Color Preset](https://user-images.githubusercontent.com/7290097/205719562-bc6cdd52-b785-4d9f-924a-def5d97dd4b8.png) | ![Mark Highlight using Filled Style Option and Default Color Text Color Preset](https://user-images.githubusercontent.com/7290097/205719586-643ac1d8-f81e-418f-91eb-66f73f05926d.png) | ![Mark Highlight using Border and Filled Style Option and Default Text Color Preset](https://user-images.githubusercontent.com/7290097/205719598-ad087b6f-dc37-4991-9440-1447ce413f62.png) |


# 🎨 Overwriting the Default styling
I've implemented overwrite classes which you can add to your Mark Highlights to independently set the style for a specific highlight despite what is set in the Style Option and Text Color Preset in Style Settings. Here's an example:

```html
<mark class="mint mark-filled mark-text-color">This highlighted text is Mint</mark>
```

Resulting in the following styling:

![Mint Mark Highlight with the Filled Style Option and Color Text Color Preset](https://user-images.githubusercontent.com/7290097/205724805-4869bf49-3a8b-4e66-8212-d284839fb206.png)

Available options for changing the Style:
- `mark-default`
- `mark-border`
- `mark-filled`
- `mark-borderandfilled`

Available options for changing the Text Color Preset:
- `mark-text-default`
- `mark-text-color`

# 💫 Using the UI Accent Colour for a Mark Highlight
You can create a highlight which uses the UI Accent Colour by ***not*** specifying the colour class.

If you want to use the UI Accent Colour and the Mark Highlight options set in Style Settings (no overwrites), you can do the following:

```html
<mark class>This highlighted text is using the UI Accent Colour and options set in Style Settings</mark>
```

Resulting in the following styling (Used Green UI Accent Colour, Border Style Option and Default Text Color Preset in Style Settings):

![Mark Highlight using Green UI Accent Colour, Border Style Option and Default Text Color Preset in Style Settings](https://user-images.githubusercontent.com/7290097/205735752-55ebee6e-c057-4204-a983-4e66cb279e63.png)

Here is an example of a Mark Highlight when the UI Accent Colour is set to Red and while using overwrite classes:

```html
<mark class="mark-filled mark-text-default">This highlighted text is Accent</mark>
```

Resulting in the following styling:

![Unspecified Colour Mark Highlight with the Filled Style Option and Default Text Color Preset](https://user-images.githubusercontent.com/7290097/205740924-aacdba4f-50d3-4fd4-b8e5-ccb607b6542d.png)


# 📑Mark Highlight Shortcuts using the Text Format Plugin
Courtesy of [@ShahriarKh](https://github.com/damiankorcz/Prism-Theme/issues/149), a guide on how to do this is available here: <br>https://github.com/damiankorcz/Prism-Theme/wiki/Mark-Highlight-Shortcuts-using-the-Text-Format-Plugin



