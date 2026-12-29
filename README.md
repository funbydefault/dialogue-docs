# Branching dialogue plugin for Unreal Engine 5, with a tree editor and Blueprint controls

Write conversations with choices in a tree editor inside Unreal Engine 5, then start them from Blueprint with a ready-made dialogue window. Made by FunByDefault.

**[Dialogue on Fab](https://www.fab.com/listings/822a7272-23b1-4ac1-95b0-e127d1afda70)** · **[Read the guide](https://funbydefault.github.io/dialogue-docs/)** · **[Compare ten dialogue plugins, five with free source code](https://funbydefault.github.io/dialogue-docs/compare.html)**

## What it does

- **Tree editor** for lines and answers, with a check that points at the broken line.
- **Conditional choices:** show an answer only if a tag, number or counter fits, and change them when it is picked.
- **Dialogue window** you can use at once, with themes and a live preview, or your own widget.
- **Separate or shared progress** for each player.
- **JSON import** for conversations written outside Unreal.
- **Optional camera and facing** components that frame the speaker.

Full C++ source is included. The first conversation in the guide needs only Blueprint.

## What it does not do

- No quest system, and no visual node graph: conversations are edited as a tree list.
- It does not read your inventory. Your game sets the tags that choices check.
- Windows 64-bit only.
- Our multiplayer tests are not finished. The guide covers setup and current limits.

If you want quests in the same plugin, or free code, the [comparison](https://funbydefault.github.io/dialogue-docs/compare.html) names others that fit better.

Which Unreal Engine versions you can download is shown on the Fab page. The plugin was made with the help of AI. This repository holds the guide only.

If Dialogue helps your project, consider an honest review on its [Fab page](https://www.fab.com/listings/822a7272-23b1-4ac1-95b0-e127d1afda70). [Report an issue](https://github.com/funbydefault/dialogue-docs/issues)
