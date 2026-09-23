> [!WARNING]
> This page documents **KernelExtensions 0.6** and is no longer maintained.
> See the new documentation site: [KernelExtensions docs](https://ldtchara.github.io/KernelExtensions/) (0.7 and later).

# Configuration Files

KernelExtensions uses XML configuration files to drive its systems. All paths are relative to the extension root.

## Trial Configuration (TrialConfig)

- Location: `Trial/<name>.xml`
- Root element: `<TrialConfig>`
- Contains global settings (effects, timers, colours, etc.) and a `<Phases>` list.
- Details: [Custom Trial System](./Custom-Trial-System)
- Example XML: [ExampleTrial.xml](https://github.com/LDTchara/KernelExtensions/blob/main/XMLExamples/ExampleTrial.xml)

## VM Attack Configuration (VMAttackConfig)

- Location: `VMATK/<name>.xml`
- Root element: `<VMAttackConfig>`
- Contains recovery mode, system logs, guide text, fake files, etc.
- Details: [VM Attack System](./VM-Attack-System)
- Example XML: [MyAttack.xml](https://github.com/LDTchara/KernelExtensions/blob/main/XMLExamples/MyAttack.xml)

## Aircraft Daemon Configuration

- Add it directly to the target computer's XML.
- Configurable attributes: `FallDuration`, `OnFailed`, `OnSaved`.
- Details: [Aircraft Daemon System](./Aircraft-Daemon-System)

## General Rules

- All paths in `file` attributes are **relative to the extension root**.
- Colour fields support names (`Red`), hex (`#FF0000`), or you know who.
- Music fields can use plain filenames, relative paths, or DLC paths; resolution is handled automatically by `MusicPathResolver`.

---

## See Also

- [Home](./Home) – Return to main index
- [配置文件 (中文)](./配置文件) – Chinese version