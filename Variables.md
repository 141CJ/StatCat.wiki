# Users can define their own variables under the [variables] section

For example, setting colors as a hex code and printing text using that color:
```
[config]
output = [ "{color} {text}", ]

[variables]
color = "#00ff59"
text = "Hello World!"
```


Another example is setting variables to "toggle" the border decoration on and off.

Here, you can comment the blank variables to make it bordered, or comment the variables with the border icons (with the blank ones uncommented) to "toggle off" the border:

```[config]

output = [
  "{top}",
  "{s}{RD}   Username  {WE}{s}  {username}",
  "{s}{YW}   Hostname  {WE}{s}  {hostname}",
  "{s}{GN}   Distro    {WE}{s}  {os}",
  "{s}{CN}   Packages  {WE}{s}  {packages}",
  "{s}{BE}  󱂬 Desktop   {WE}{s}  {desktop}",
  "{s}{MA}   Terminal  {WE}{s}  {terminal}",
  "{s}{RD}   Shell     {WE}{s}  {shell}",
  "{s}{YW}   CPU       {WE}{s}  {cpu}",
  "{s}{GN}   Memory    {WE}{s}  {used_mem_gb}GB/{free_mem_gb}GB",
  "{s}{CN}   Uptime    {WE}{s}  {uptime}",
  "{s}{BE}   Colors    {WE}{s}  {BK}{CI}{RD}{CI}{YW}{CI}{GN}{CI}{CN}{CI}{BE}{CI}{MA}{CI}",
  "{bottom}",
]

[variables]
BK        = "\u001b[30m" # Black
RD         = "\u001b[31m" # Red
GN       = "\u001b[32m" # Green
YW      = "\u001b[33m" # Yellow
BE        = "\u001b[34m" # Blue
MA     = "\u001b[35m" # Magenta
CN        = "\u001b[36m" # Cyan
WE       = "\u001b[37m" # White
#s = "│"
#top = "╭──────────────╮"
#bottom = "╰──────────────╯"
s = ""
top = ""
bottom = ""

CI = "󰣏 " # Colors icon

```
