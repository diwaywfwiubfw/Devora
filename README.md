# Devora UI

A Roblox GUI library for executor scripts. One file, one `loadstring`, no assets to host, no external dependencies. Every control is drawn in code, themed from a single palette, and animated from one motion table.

**What it is not:** it is not a Roblox Studio plugin, not a game framework, and not a data store. It does not save to a server, it does not phone home, and it will not draw anything a plain Roblox client refuses to draw.

---

## Requirements

- A Luau executor with `loadstring` and `game:HttpGet` (for the icon and font files).
- A Roblox client. Nothing is server-side.
- Optional: `setclipboard` for the copy buttons. Without it they quietly do nothing.

**Icons and fonts come over HTTP.** On first load the library fetches the lucide icon set and the Valley Sans font files. If that fails (offline executor, no HTTP), the library logs a warning and carries on with text labels and the default font: every component still builds and works, it just looks plainer.

---

## Loading

```lua
local Devora = loadstring(game:HttpGet("https://raw.githubusercontent.com/your-name/your-repo/main/DevoraUI.lua"))()

local window = Devora:Window({ Title = "Devora", Subtitle = "Aurora build" })
```

The file returns the library table. Loading it creates no window and starts nothing: the only side effect is that it also publishes itself to `getgenv().Devora` when that name is free.

```lua
local UI = getgenv().Devora
```

---

## Quick start

```lua
local UI = loadstring(game:HttpGet("https://raw.githubusercontent.com/your-name/your-repo/main/DevoraUI.lua"))()

local window = UI:Window({
    Title = "Devora",
    Subtitle = "v1.0",
    Icon = "sparkles",
    Size = UDim2.fromOffset(820, 560),
    Theme = "Midnight",
    Keybind = Enum.KeyCode.RightControl,
    ConfigurationSaving = { Enabled = true, FolderName = "Devora", FileName = "Layout" },
})

local main = window:Tab({ Name = "Main", Icon = "house", Desc = "Everyday controls" })

main:Section("Settings")

main:Toggle({ Name = "Enabled", Default = true, Callback = function(on)
    print("enabled:", on)
end })

main:Slider({ Name = "Speed", Min = 1, Max = 100, Default = 24, Suffix = "%" })

main:Button({ Name = "Run", Icon = "play", Callback = function()
    window:Notify({ Title = "Devora", Content = "Running.", Type = "Success" })
end })
```

---

## The config surface

Everything you would otherwise edit inside the library is reachable from your own script.

| Surface | Type | What it does |
| --- | --- | --- |
| `getgenv().Devora` | table | The library itself, published on load. |
| `UI:Window(opts)` | function | Builds a window. Alias: `UI.CreateWindow`. |
| `UI:SetTheme(name, instant)` | function | Applies a preset by name. `instant` skips the crossfade. |
| `UI:GetTheme()` | function | Returns a copy of the active palette. |
| `UI:SetCornerRadius(px, instant)` | function | Corner radius in pixels, clamped 0-20. |
| `UI:GetCornerRadius()` | function | Current corner radius in pixels. |
| `UI.Roundness` | number | Radius multiplier behind the setter. Default `1.7`. |
| `UI.Motion` | table | Animation switches and durations. |
| `UI.Theme` | table | The live palette. Read it, do not write it. |
| `UI.ThemePresets` | table | All presets by name. |
| `UI.Flags` | table | Every component created with a `Flag`. |
| `UI:Destroy()` | function | Tears down every window and connection. |

```lua
local UI = getgenv().Devora

UI:SetTheme("Nebula")
UI:SetTheme("Nebula", true)

UI:SetCornerRadius(20)
print(UI:GetCornerRadius())

UI.Motion.Enabled = false
UI.Motion.Speed = 1.3
UI.Motion.Stagger = 0.06
```

### Motion

| Field | Default | What it does |
| --- | --- | --- |
| `Enabled` | `true` | Master switch. `false` makes every transition instant. |
| `Speed` | `1.3` | Duration multiplier. Higher is slower. |
| `GeometryStyle` | `Enum.EasingStyle.Back` | Curve for position and size tweens. |
| `ValueStyle` | `Enum.EasingStyle.Quint` | Curve for value tweens: sliders, gauges, progress. |
| `Stagger` | `0.06` | Seconds between cards when a tab reveals. |
| `EntranceScale` | `0.74` | Starting scale for a window entrance. |
| `EntranceRotation` | `4` | Starting rotation in degrees. |
| `IntroLift` | `34` | Pixels a card rises on entrance. |
| `HoverLift` | `0.07` | Scale added on hover. |

### Window options

```lua
UI:Window({
    Title = "Devora",
    Subtitle = "Aurora build",
    Icon = "sparkles",
    Logo = "rbxassetid://0",
    Size = UDim2.fromOffset(820, 560),
    Theme = "Midnight",
    DefaultTheme = "Midnight",
    CornerRadius = 17,
    UIScale = 1,
    Density = "Comfortable",
    AdaptiveSize = true,
    BackgroundTransparency = 0,
    IslandDraggable = true,
    Keybind = Enum.KeyCode.RightControl,
    ConfigurationSaving = { Enabled = true, FolderName = "Devora", FileName = "Layout" },
})
```

`Name` works in place of `Title`, `LoadingSubtitle` in place of `Subtitle`, and `ToggleUIKeybind` in place of `Keybind`. `Keybind` accepts an `Enum.KeyCode` or its name as a string. `Density` is `"Comfortable"` or `"Compact"`.

---

## Themes

Sixteen presets. `UI:SetTheme(name)` with any of these:

`Midnight` `Ocean` `Rose` `Emerald` `Amber` `Mono` `Nebula` `Synthwave` `Sakura` `Velvet` `Crimson` `Sunset` `Gold` `Cyber` `Toxic` `Matcha`

Every component reads its colours from the active palette, so a theme change repaints everything that is already on screen, including charts and tables.

---

## Components

Every component is a method on a `Tab` unless marked as a window method. All of them accept `Name` (alias `Title`) and most accept `Desc` (alias `Description`); the tables below list the rest.

### Layout and structure

| Method | Options | Notes |
| --- | --- | --- |
| `Tab:Section(text)` | string, or `{ Name = ..., Visible = false }` | Section header with a rule. |
| `Tab:Divider(opts)` | `Text`, `Visible` | A hairline, optionally labelled. |
| `Tab:Groupbox(opts)` | `Name`, `Icon`, `Side`, `Collapsed`, `PopOut`, `PoppedOut`, `Visible` | Bordered group, can start collapsed or pop out. |
| `Tab:Tabbox(opts)` | `Name`, `Tabs`, `Side`, `Visible` | Inner tab strip. |
| `Tab:AddLeftTabbox(opts)` | `Name`, `Side` | Two-column layout, box on the left. |
| `Tab:AddRightTabbox(opts)` | `Name`, `Side` | Two-column layout, box on the right. |
| `Tab:SubTab(opts)` | `Name`, `Icon`, `EmptyText` | A nested page inside a tab. |
| `Tab:SelectSubTab(tab)` | the handle from `SubTab` | Switches the active sub page. |
| `Tab:ButtonRow(opts)` | `Buttons`, `Name`, `Icon`, `Side`, `Visible` | Several buttons on one line. |
| `Tab:Breadcrumb(opts)` | `Items` | Path trail; last item is emphasised. |
| `Tab:KeyValue(opts)` | `Rows` | Two-column detail list, label left, value right. |

```lua
main:Section("Account")

main:Groupbox({ Name = "Advanced", Collapsed = true })
main:Divider({ Text = "or" })

local box = main:Tabbox({ Name = "Panes", Tabs = { { Name = "One" }, { Name = "Two" } } })

main:Breadcrumb({ Items = { "Devora", "Main", "Account" } })
main:KeyValue({ Rows = { { Name = "Version", Value = "1.0" }, { Name = "Channel", Value = "Stable" } } })
```

### Text and content

| Method | Options | Notes |
| --- | --- | --- |
| `Tab:Label(opts)` | `Text`, `Color`, `Update`, `UpdateRate` | One line of text. `Update` is a function returning the string. |
| `Tab:Paragraph(opts)` | `Name`, `Content`, `Desc`, `Icon`, `Style`, `Callback` | Wrapped body copy. |
| `Tab:CodeBlock(opts)` | `Name`, `Lines` | Numbered lines with a copy button that degrades to nothing without a clipboard. |
| `Tab:EmptyState(opts)` | `Name`, `Desc`, `Icon` | Centred empty placeholder. |
| `Tab:Skeleton(opts)` | `Lines` | Shimmering loading bars. |
| `Tab:Timeline(opts)` | `Items` | Connected activity feed. |
| `Tab:OrderList(opts)` | `Items`, `Name`, `Desc`, `Numbered`, `Arrows`, `MaxRows`, `EmptyText`, `SupportedExecutors` | Reorderable list. |

```lua
main:Label({ Text = "Signed in", Update = function() return tostring(#UI.Windows) end })

main:Paragraph({ Name = "About", Content = "A short paragraph that wraps inside the card." })

main:CodeBlock({ Name = "Load it", Lines = { "local UI = loadstring(game:HttpGet(url))()", "UI:Window({ Title = \"Devora\" })" } })

main:Timeline({ Items = { { Title = "Window opened", Desc = "2 minutes ago" }, { Title = "Config saved", Desc = "just now" } } })
```

### Controls

| Method | Options | Notes |
| --- | --- | --- |
| `Tab:Button(opts)` | `Name`, `Desc`, `Icon`, `Callback`, `Confirm`, `HoldToConfirm`, `Style` | Click action. `Confirm` asks first, `HoldToConfirm` requires a press and hold. |
| `Tab:Toggle(opts)` | `Name`, `Desc`, `Default`, `Callback` | On/off switch. |
| `Tab:Slider(opts)` | `Name`, `Min`, `Max`, `Default`, `Step`, `Suffix`, `Callback`, `OnRelease` | Range slider. |
| `Tab:Dropdown(opts)` | `Name`, `Options`, `Default`, `Multi`, `MaxRows`, `Stacked`, `Searchable`, `SearchPlaceholder`, `SearchAfter`, `NoneText`, `AllowNone`, `ClearAllText`, `SelectAllText`, `EmptyText`, `NoResultsText`, `PopupWidth`, `Callback` | Single or multi select with optional search. |
| `Tab:Input(opts)` | `Name`, `Placeholder`, `Default`, `Icon`, `Numeric`, `Callback` | Text field. |
| `Tab:Keybind(opts)` | `Name`, `Default`, `Callback`, `OnChanged` | Captures a key. |
| `Tab:ColorPicker(opts)` | `Name`, `Desc`, `Default`, `Callback` | Full colour panel. |
| `Tab:Stepper(opts)` | `Name`, `Min`, `Max`, `Default`, `Step`, `Suffix`, `Callback` | Numeric stepper. |
| `Tab:Progress(opts)` | `Name`, `Desc`, `Value`, `Default`, `Format`, `Color`, `TextColor`, `Callback` | Progress bar, value 0 to 1. |
| `Tab:TagInput(opts)` | `Name`, `Tags`, `Placeholder`, `Callback` | Chip input; `:Add`, `:Remove`, `:Get`. |
| `Tab:Rating(opts)` | `Name`, `Value`, `Max`, `Callback` | Star rating; `:Set`, `:Get`. |
| `Tab:Tree(opts)` | `Name`, `Nodes` | Collapsible tree; `:Toggle`, `:ExpandAll`. |
| `Tab:Wizard(opts)` | `Steps`, `Desc`, `Callback` | Stepped flow with a progress spine; `:Next`, `:Back`, `:Get`. |

```lua
main:Toggle({ Name = "Auto run", Default = false, Callback = function(on) end })

main:Slider({ Name = "Speed", Min = 0, Max = 100, Default = 50, Step = 5, Suffix = "%" })

main:Dropdown({ Name = "Mode", Options = { "Fast", "Balanced", "Quiet" }, Default = "Balanced", Multi = false })

main:Input({ Name = "Name", Placeholder = "Your name" })

main:Keybind({ Name = "Toggle UI", Default = "RightControl" })

main:Progress({ Name = "Loading", Value = 0.35 })

local tags = main:TagInput({ Name = "Filters", Tags = { "Aim" } })
tags:Add("Movement")

local rating = main:Rating({ Name = "Rate it", Value = 4 })
rating:Set(5)

local tree = main:Tree({ Nodes = { { Name = "Devora", Children = { { Name = "Window" }, { Name = "Theme" } } } } })
tree:ExpandAll()

local wizard = main:Wizard({ Steps = { "Account", "Details", "Review" } })
wizard:Next()
wizard:Back()
```

### Data and charts

| Method | Options | Notes |
| --- | --- | --- |
| `Tab:LineChart(opts)` | `Name`, `Data`, `Height` | Line that draws itself in; `:Draw`, `:SetData`. |
| `Tab:BarChart(opts)` | `Name`, `Data`, `Height` | Bars that grow; `:SetData`. |
| `Tab:Gauge(opts)` | `Name`, `Desc`, `Value`, `Size`, `Callback` | Arc that sweeps to its value; `:Set`, `:Get`. |
| `Tab:Heatmap(opts)` | `Name`, `Rows`, `Columns`, `Data` | Grid of cells, intensity from 0 to 1; `:SetData`. |
| `Tab:Calendar(opts)` | `Month`, `Year`, `Marked` | Month grid with marked days; `:SetMonth`. |
| `Tab:Table(opts)` | `Name`, `Desc`, `Columns`, `Rows`, `Editable`, `AllowAdd`, `AllowRemove`, `AddText`, `NewRow`, `Search`, `SearchPlaceholder`, `Sortable`, `SortBy`, `SortDescending`, `Rank`, `Highlight`, `RowHeight`, `MaxRows`, `EmptyText`, `NoMatchText`, `OnChanged`, `OnRowClick`, `Callback` | Sortable, searchable table. |
| `Tab:Log(opts)` | `Name`, `Desc`, `MaxEntries`, `Timestamps`, `TimeFormat`, `Lines`, `MaxRows`, `EmptyText` | Appending log view; `:Push`, `:Clear`, `:Get`, `:SetTitle`, `:SetMaxEntries`. |
| `Tab:Status(opts)` | `Name`, `Value`, `Style`, `Tone`, `Color`, `ValueColor`, `Prefix`, `Suffix`, `Pulse`, `Flash`, `Pin`, `Wrap`, `Max`, `Update`, `UpdateRate` | One status line. `Style` is `Plain`, `Row`, `Badge`, `Dot`, `Bar` or `Stat`. |
| `Tab:StatusList(opts)` | `Name`, `Rows`, `MaxRows`, `EmptyText`, `Update`, `UpdateRate` | Several status rows in one card. |
| `Tab:SwatchGrid(opts)` | `Name`, `Colors`, `Callback` | Colour swatches; `:Select`, `:Get`. |

```lua
main:LineChart({ Name = "Revenue", Data = { 8, 14, 11, 19, 16, 24 }, Height = 156 })

main:BarChart({ Name = "Sessions", Data = { 18, 26, 12, 32, 22 }, Height = 150 })

local gauge = main:Gauge({ Name = "Storage", Value = 0.62 })
gauge:Set(0.8)

main:Heatmap({ Name = "Activity", Rows = 5, Columns = 14 })

main:Calendar({ Month = 12, Year = 2026, Marked = { 3, 9, 21 } })

main:Table({
    Name = "Players",
    Columns = { { Name = "Name" }, { Name = "Score" } },
    Rows = { { "one", 10 }, { "two", 24 } },
})

local log = main:Log({ Name = "Output", MaxEntries = 200 })
log:Push("Loaded")

main:Status({ Name = "Motion", Value = "On", Style = "Badge", Tone = "Success" })

main:StatusList({ Name = "Runtime", Rows = { { Name = "Theme", Value = "Midnight", Tone = "Accent" } } })

local swatches = main:SwatchGrid({ Name = "Accents" })
swatches:Select("#4ADE80")
```

### Media

| Method | Options | Notes |
| --- | --- | --- |
| `Tab:Image(opts)` | `Image`, `ScaleType`, `Color` | Static image with rounded corners. |
| `Tab:Viewport(opts)` | `Model`, `Clone`, `Distance`, `Angle`, `Pitch`, `FieldOfView`, `Ambient`, `LightColor`, `Spin`, `SpinSpeed` | Live 3D preview of a model. |

```lua
main:Image({ Image = "rbxassetid://0", ScaleType = "Fit" })

main:Viewport({ Model = game.Workspace:FindFirstChild("Dummy"), Distance = 6, Spin = true })
```

### Managers

| Method | Options | Notes |
| --- | --- | --- |
| `Tab:ConfigManager(opts)` | `Name`, `Rows`, `Placeholder` | Save, load, rename and delete layouts. |
| `Tab:ThemeManager(opts)` | `Name`, `Colors`, `Customize`, `Background`, `CornerRadius`, `Density`, `Dim`, `DragStyle`, `IslandStyle`, `DragSkeleton`, `AdaptiveSize`, `Menu`, `MenuIcon`, `MenuName`, `MenuSide`, `Placeholder`, `Flag` | Theme picker plus custom colours. |

```lua
main:ConfigManager({ Name = "Configs" })
main:ThemeManager({ Name = "Themes" })
```

### Window methods

| Method | Options | Notes |
| --- | --- | --- |
| `Window:Tab(opts)` | `Name`, `Icon`, `Desc`, `PageTitle`, `EmptyText` | Adds a sidebar tab and returns it. |
| `Window:SelectTab(tab)` | the tab handle | Switches tabs. |
| `Window:Notify(opts)` | `Title`, `Content`, `Type`, `Duration`, `Icon` | Toast. `Type` is `Info`, `Success`, `Warning` or `Error`. |
| `Window:Dialog(opts)` | `Title`, `Content`, `Buttons`, `Icon`, `OnCancel`, `CloseOnBackdrop` | Modal with custom buttons. |
| `Window:Confirm(opts)` | `Title`, `Content`, `Callback`, `ConfirmText`, `CancelText`, `Icon`, `OnCancel` | Yes/no modal. |
| `Window:Minimize()` / `Window:Restore()` | none | Collapse to the island, or bring it back. |
| `Window:SetMinimized(state)` | boolean | Sets the collapsed state. |
| `Window:Toggle(open)` | boolean or nil | Show or hide the window. |
| `Window:SetKeybind(keyCode)` | `Enum.KeyCode` | Rebinds the show/hide key. |
| `Window:SetToggleButton(state)` | boolean | Floating button that opens the window. |
| `Window:SetToggleButtonIcon(icon)` | icon name | Icon for that button. |
| `Window:SetToggleButtonPlatform(platform)` | `"Auto"`, `"Desktop"`, `"Mobile"` | Where the button appears. |
| `Window:SetSize(size)` / `Window:GetSize()` | `UDim2` | Window size. |
| `Window:SetUIScale(n)` / `Window:GetUIScale()` | number | Whole-window scale. |
| `Window:SetDensity(d)` / `Window:GetDensity()` | `"Comfortable"`, `"Compact"` | Row density. |
| `Window:SetAdaptiveSize(b)` / `Window:GetAdaptiveSize()` | boolean | Shrink to fit small screens. |
| `Window:SetDragStyle(style)` / `Window:GetDragStyle()` | `"Island"`, `"Window"` | How dragging moves things. |
| `Window:SetIslandStyle(style)` / `Window:GetIslandStyle()` | style name | Look of the minimised island. |
| `Window:SetTransparent(n)` | 0-1 | Window background transparency. |
| `Window:SetDim(n)` | 0-1 | Dim behind the window. |
| `Window:SetBackdrop(name)` | preset name | Background behind the window. |
| `Window:SetBackdropTint(color)` | `Color3` | Tint over that backdrop. |
| `Window:SetWeather(kind)` | `"Rain"`, `"Snow"`, `"Ember"`, `"Sakura"`, `"Fireflies"` | Particle layer. |
| `Window:SetWeatherMode(mode)` | `"Screen"`, `"UI"` | Weather behind the screen or inside the window. |
| `Window:SetWeatherDensity(n)` / `Window:SetWeatherSpeed(n)` | number | Particle tuning. |
| `Window:SetKeepOnScreen(b)` | boolean | Clamp the window into the viewport. |
| `Window:SetHideName(b)` / `Window:SetHideAvatar(b)` | boolean | Hide parts of the profile header. |
| `Window:Rejoin()` / `Window:ServerHop()` / `Window:JoinLowestServer()` | none | Server actions. |
| `Window:CopyToClipboard(text)` | string | Safe copy; no-op without the API. |
| `Window:Destroy()` | none | Removes the window and its connections. |
| `Window:CloudConfigs(opts)` | `Name`, `PageSize`, `MaxTags`, `MineFilter`, `OnFetch`, `OnFetchCode`, `OnPublish`, `OnInstall`, `OnLike`, `OnDelete`, `OnReport`, `OnUpdate` | Browse and install shared configs. Needs your own backend. |

```lua
window:Notify({ Title = "Devora", Content = "Loaded.", Type = "Success", Duration = 4 })

window:Confirm({ Title = "Delete config?", Content = "This cannot be undone.", Callback = function() end })

window:Minimize()
window:Restore()
window:SetWeather("Rain")
window:SetBackdrop("Deep Violet")
```

Background presets: `Deep Violet`, `Blood Red`, `Cyanic`, `Amber Glow`, `Bloomings`, `Lavender Pink`.

### Config and theme persistence

```lua
window:SaveConfig("daily")
window:LoadConfig("daily")
window:ListConfigs()
window:DeleteConfig("daily")
window:RenameConfig("daily", "evening")
window:ResetConfig()
window:ExportConfig()
window:ImportConfig("...")
window:ConfigExists("daily")

window:SaveTheme("mine")
window:LoadTheme("mine")
window:ListThemes()
window:DeleteTheme("mine")

window:SetAutoload(true)
window:GetAutoload()
window:SetMinimizeOnStart(true)
```

Configs are written with `writefile` and `isfile`. Without those functions the buttons still draw and simply report that saving is unavailable.

---

## Client-only, executor-only

| Needs nothing but a client | Needs an executor |
| --- | --- |
| Every component, chart, table, calendar, wizard, tree, tag input, rating, code block, skeleton, empty state | `loadstring`, `game:HttpGet` for icons and fonts |
| Themes, corner radius, motion settings | `writefile` / `isfile` for saved configs and themes |
| Window dragging, resizing, tabs, notifications | `setclipboard` for copy buttons |
| Backdrops and weather | `queue_on_teleport` and friends for server hopping |

Nothing here throws when a capability is missing. Each one degrades: copy goes quiet, config buttons report unavailable, icons fall back to text.

---

## Preview

![Devora UI](devora-preview.png)

The image above is an HTML render built from the library's own palette, corner radius and card geometry, with the real lucide glyphs. It is not a screenshot from Roblox Studio: the live window adds the motion, the hover states and the particle backdrops that a still cannot show.

---

## License

Do what you want with it. Credit is nice, not required.
