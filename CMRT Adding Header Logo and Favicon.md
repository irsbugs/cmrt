# Adding Header Logo and Favicon

## Introduction

WordPress supports a Header Logo added to the top left-hand side of the Header. This Logo may contains the logo graphic and the title. It may be a Scalable Vector Graphics (SVG) file. The logo grahic may also be used as the icon that is displayed in the Web-browser tab (Favicon). For WordPress the icon file should be a Portable Network Graphics (PNG) file. Using a SVG editor, like *Inkscape*, there is a feature to *Export* the graphic to a .png file with the desired 512 x 512 pixel size.

## Install Inkscape

Inkscape may be installed on a Ubuntu PC with the command `snap install inkscape`


## Create Logo

## Exporting Logo for Favicon

## Uploading file to WordPress

Wordpress Header Logo. Note the title to the right of the logo, is written in a white font and is therefore not displayed.

![Wordpress Header Logo](images/logo/logo_title_2027_v1.svg) 


Favicon Logo as SVG

![Favicon as SVG](images/logo/logo_square_2027_v1.svg)

Favicon Logo as PNG

![Favicon as SVG](images/logo/logo_square_2027_v1.png)

WordPress Header as text in the SVG file

```xml
<g
     inkscape:groupmode="layer"
     id="layer1"
     inkscape:label="Layer 1" />
  <g
     inkscape:groupmode="layer"
     id="layer2"
     inkscape:label="Layer 2">
    <rect
       x="10"
       y="10"
       width="80"
       height="40"
       rx="20"
       ry="20"
       fill="#222926"
       id="rect1" />
    <text
       x="50"
       y="30.5"
       fill="#c88a2b"
       font-family="Lato, 'Liberation Sans', sans-serif"
       font-size="18"
       font-weight="700"
       text-anchor="middle"
       dominant-baseline="central"
       id="text1">CMRT</text>
    <text
       x="104"
       y="23"
       fill="#ffffff"
       font-family="Lato, 'Liberation Sans', sans-serif"
       font-size="15.5"
       font-weight="400"
       dominant-baseline="central"
       id="text2"><tspan
         x="104"
         dy="0"
         id="tspan1">Castlemaine Maryborough</tspan><tspan
         x="104"
         dy="19"
         id="tspan2">Rail Trail</tspan></text>
  </g>
</svg>

```

Display file

images/logo/logo_title_2027_v1.txt


