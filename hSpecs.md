# hSpecs

## What are hSpecs?

**hSpecs**, or *Hostname-based Specialisations* are a way to use the same **keep** across multiple systems, but with variations for each system.

The **keep.json** in the root of your keep that you know and love is the **common manifest**, which will be shared across *both systems*  
To create an hSpec for a system, first create the **hSpecs** (case-sensitive) directory inside your keep's root. In there, create a json file for each of your systems, with the hostname of each system. For example: My main laptop is called `bridge`, and my old laptop is called `branflakes`. To create an hSpec for these systems, I would create `bridge.json` and `branflakes.json` inside the **hSpecs** directory.

## Structure of an hSpec

hSpec **json** files are structured *exactly the same* as the regular keep.json.

```json
{
    "links": [
        { "source": "path/relative/to/keep/root", "target": "where/you/want/it/to/be/linked/to" }
    ]
}
```

For example, if I want `branflakes` to have its own Alacritty config, I could have made it as such inside `branflakes.json`:

```json
{
    "links": [
        { "source": "config/alacritty.branflakes", "target": "~/.config/alacritty" }
    ]
}
```