ASCII can be printed as decoration to the left of the output array you defined.
If there's any back slash characters ("\") they have to be doubled, or else it will result in an error.

For example, this will return an error:
```
ascii = [
"          /\         ",
"         /  \        ",
"        /\   \       ",
"       /      \      ",
"      /   ,,   \     ",
"     /   |  |  -\    ",
"    /_-''    ''-_\   ",
]
```
The fixed version:
```
ascii = [
"                     ",
"                     ",
"          /\\         ",
"         /  \\        ",
"        /\\   \\       ",
"       /      \\      ",
"      /   ,,   \\     ",
"     /   |  |  -\\    ",
"    /_-''    ''-_\\   ",
"                     ",
"                     ",
"                     ",
]
```


# Colors
You can also display colors from either the default variables or the ones you defined, for example, this will make it print all blue:
```
ascii = [
"{BE}          /\\         ",
"{BE}         /  \\        ",
"{BE}        /\\   \\       ",
"{BE}       /      \\      ",
"{BE}      /   ,,   \\     ",
"{BE}     /   |  |  -\\    ",
"{BE}    /_-''    ''-_\\   ",
]
```
You can use as many colors/variables as you want and where ever you want, but it will likely get messy

# Issue

<details>
  <summary>Array printing under ASCII</summary>
  
  ![](https://github.com/FluffoCJ/StatCat/blob/main/images/error.png)

  To fix this, you need to add blank lines to the ascii. 

  The amount of lines in the ascii must be the same as your output array. Example:
  ```
  output = [
  "╭──────────────╮",                     # 1
  "│{RD}   Username  {WE}│  {username}", # 2
  "│{YW}   Hostname  {WE}│  {hostname}", # 3
  "│{GN}   Distro    {WE}│  {os}",       # 4
  "│{CN}   Packages  {WE}│  {packages}", # 5
  "│{BE}  󱂬 Desktop   {WE}│  {desktop}",  # 6 
  "│{MA}   Terminal  {WE}│  {terminal}",  # 7
  "│{RD}   Shell     {WE}│  {shell}",     # 8
  "│{YW}   CPU       {WE}│  {cpu}",       # 9 
  "│{GN}   Memory    {WE}│  {used_mem_gb}GB/{free_mem_gb}GB",  #10
  "│{CN}   Uptime    {WE}│  {uptime}",                         # 11
  "│{BE}   Colors    {WE}│  {BK}{CI}{RD}{CI}{YW}{CI}{GN}{CI}{CN}{CI}{BE}{CI}{MA}{CI}", # 12
  "╰──────────────╯", # 13
]

[general]
ascii = [
"                     ",  # 1
"                     ",  # 2
"                     ",  # 3
"          /\\         ", # 4
"         /  \\        ", # 5 
"        /\\   \\       ",# 6
"       /      \\      ", # 7
"      /   ,,   \\     ", # 8
"     /   |  |  -\\    ", # 9
"    /_-''    ''-_\\   ", # 10
"                     ",  # 11
"                     ",  # 12
"                     ",  # 13
]

  ```
</details>
