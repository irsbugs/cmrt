# Adding Header Logo and Favicon

## Introduction

WordPress supports a Header Logo added to the top left-hand side of the Header. This Logo may contain the logo graphic and the title. There are advantages in the file being a Scalable Vector Graphics (SVG) file. Ideally the logo graphic may also be used as the icon that is displayed in the Web-browser tab, the *Favicon*. However if the logo is unsuitable as a favicon then a replacement graphic needs to be created. For WordPress the icon file should be a Portable Network Graphics (PNG) file. Using a SVG editor, like *Inkscape*, there is a feature to *Export* the graphic to a .png file with the desired 512 x 512 pixel size to meet WordPress requirements.

## Install Inkscape

Inkscape, a Scalable Vector Graphics editor, may be installed on a Ubuntu PC with the command `$ snap install inkscape`


## Create Logo

The Logo is created using the *Inkscape* application. The mouse can be used to build the logo, however it is difficult to get dimensions exact. They can be set more exactly using the fields displayed in Inkscape. Alternatively the .svg file can be edited with a text editor, like pluma, and dimensions displayed as 49.999876 can be set to 50, etc.

Inkscape *layers* is a handy feature to use during the creation of the Logo svg file. This aids in editing the graphic.

## Exporting Logo for Favicon

WordPress expects the *Favicon* to be a 512 x 512 pixel .png file. Inkscape provides an *Export* feature that provides this capability. The layer in Inkscape may be used to create a square coloured background. This helps with exporting to png to have dimensions of 512 x 512.

## SVG files blocked from uploading to WordPress

WordPress blocks .svg uploads by default because SVG files are XML-based and can contain malicious JavaScript, creating a Cross-Site Scripting / XSS security risk if uploaded by untrusted users or downloaded from unknown sources.

Since a SVG file will be used for the header logo the following is performed to allow its uploading:

Use a the WordPress Plugin Safe SVG (by 10up). Install the plugin and then *Activate*.

Note that *Safe SVG* works out of the box with no extra configuration required, and automatically sanitizes SVGs on upload. However after performing the SVG file uploading it is good practice to *Deactivate* the *Safe SVG* plugin.

## Uploading to Media

With *Safe SVG* activated, the .svg files may be uploaded. Go to *Media → Add New Media File* and upload the .svg logo. Also upload the ,png favicon.

## Changing the Favicon

Update the site favicon (browser tab icon).

*Appearance → Customize → General Settings → Site Identity*, click on *Change image*, choose the square favicon image, and click *Publish*.

Verification: The tiny icon in your Firefox browser tab updates to the new CMRT emblem.

## Changing the Page Header Logo and Title

Go to *Divi → Theme Options*. 
Right near the top under the *General* tab, find the *Logo* row, click *Upload*, select the new transparent logo from your Media Library, and click *Set As Logo*. Scroll down and click the green *Save Changes* button.

Verification: Refresh *staging.cmrailtrail.org.au* (Ctrl + Shift + R) and check that the new logo sits cleanly in the top-left of the dark green header bar.


## Displaying the SVG and PNG files...

Wordpress Header Logo. Note that the title, to the right of the logo, is written in a white font and is therefore not visible in this document as it also has a white background.

![Wordpress Header Logo](images/logo/logo_title_2027_v1.svg) 


Favicon Logo as SVG.

This was too dark to be used as a favicon. After its size is reduced to fit into a browser tab the orange colour lettering of *CMRT* is lost. The actual Logo is an oblong shape and will not transform to the square 512 x 512 pixels for the png file. To overcome this a square dark green background was added.

![Favicon as SVG](images/logo/logo_square_2027_v1.svg)

Favicon Logo as PNG

![Favicon as PNG](images/logo/logo_square_2027_v1.png)

Due to the small size of the favicon in a browser tab and the dark colours the above is unsuitable as a favicon. The following was drafted as an alternative. It's lower layer is a white square which is not visible in this document.

![Favicon V4 as PNG](images/logo/logo_square_2027_v4.png)

## Contents of the SVG files

WordPress Header as text in the SVG file. Note that *Layer1* is empty. It is reserved for adding the dark green backgroup during development.

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg
   viewBox="0 0 320 60"
   width="320"
   height="60"
   role="img"
   aria-label="CMRT — Castlemaine Maryborough Rail Trail"
   version="1.1"
   id="svg2"
   sodipodi:docname="logo_title_2027_v1.svg"
   inkscape:version="1.4.4 (dcaf3e7d9e, 2026-05-05)"
   xmlns:inkscape="http://www.inkscape.org/namespaces/inkscape"
   xmlns:sodipodi="http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd"
   xmlns="http://www.w3.org/2000/svg"
   xmlns:svg="http://www.w3.org/2000/svg">
  <defs
     id="defs2" />
  <sodipodi:namedview
     id="namedview2"
     pagecolor="#ffffff"
     bordercolor="#000000"
     borderopacity="0.25"
     inkscape:showpageshadow="2"
     inkscape:pageopacity="0.0"
     inkscape:pagecheckerboard="0"
     inkscape:deskcolor="#d1d1d1"
     inkscape:zoom="3.809375"
     inkscape:cx="71.271534"
     inkscape:cy="20.344545"
     inkscape:window-width="1366"
     inkscape:window-height="678"
     inkscape:window-x="0"
     inkscape:window-y="28"
     inkscape:window-maximized="1"
     inkscape:current-layer="layer1" />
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

The Logo only as text in the SVG file, but was too dark to be a favicon...

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg
   viewBox="0 0 80 80"
   width="80"
   height="80"
   role="img"
   aria-label="CMRT — Castlemaine Maryborough Rail Trail"
   version="1.1"
   id="svg2"
   sodipodi:docname="logo_square_2027_v1.svg"
   inkscape:version="1.4.4 (dcaf3e7d9e, 2026-05-05)"
   inkscape:export-filename="logo_square_2027_v1.png"
   inkscape:export-xdpi="614.40002"
   inkscape:export-ydpi="614.40002"
   xmlns:inkscape="http://www.inkscape.org/namespaces/inkscape"
   xmlns:sodipodi="http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd"
   xmlns="http://www.w3.org/2000/svg"
   xmlns:svg="http://www.w3.org/2000/svg">
  <defs
     id="defs2" />
  <sodipodi:namedview
     id="namedview2"
     pagecolor="#ffffff"
     bordercolor="#000000"
     borderopacity="0.25"
     inkscape:showpageshadow="2"
     inkscape:pageopacity="0.0"
     inkscape:pagecheckerboard="0"
     inkscape:deskcolor="#d1d1d1"
     inkscape:zoom="3.809375"
     inkscape:cx="34.388843"
     inkscape:cy="34.257588"
     inkscape:window-width="1366"
     inkscape:window-height="678"
     inkscape:window-x="0"
     inkscape:window-y="28"
     inkscape:window-maximized="1"
     inkscape:current-layer="layer1" />
  <g
     inkscape:groupmode="layer"
     id="layer1"
     inkscape:label="Layer 1"
     transform="scale(1,1.022651)">
    <rect
       style="fill:#1b4332;stroke-width:1.01296"
       id="rect2"
       width="80"
       height="78.228058"
       x="0"
       y="0" />
  </g>
  <g
     inkscape:groupmode="layer"
     id="layer2"
     inkscape:label="Layer 2">
    <rect
       x="0"
       y="20"
       width="80"
       height="40"
       rx="20"
       ry="20"
       fill="#222926"
       id="rect1" />
    <text
       x="38.974571"
       y="40.362526"
       fill="#c88a2b"
       font-family="Lato, 'Liberation Sans', sans-serif"
       font-size="18px"
       font-weight="700"
       text-anchor="middle"
       dominant-baseline="central"
       id="text1"
       style="font-size:26.4567px">CMRT</text>
  </g>
</svg>
```

The .svg code that is used to create the favicon which is just the orange letters

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg
   viewBox="0 0 80 80"
   width="80"
   height="80"
   role="img"
   aria-label="CMRT — Castlemaine Maryborough Rail Trail"
   version="1.1"
   id="svg2"
   sodipodi:docname="logo_square_2027_v4.svg"
   inkscape:version="1.4.4 (dcaf3e7d9e, 2026-05-05)"
   inkscape:export-filename="logo_square_2027_v4.png"
   inkscape:export-xdpi="614.40002"
   inkscape:export-ydpi="614.40002"
   xmlns:inkscape="http://www.inkscape.org/namespaces/inkscape"
   xmlns:sodipodi="http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd"
   xmlns="http://www.w3.org/2000/svg"
   xmlns:svg="http://www.w3.org/2000/svg">
  <defs
     id="defs2" />
  <sodipodi:namedview
     id="namedview2"
     pagecolor="#ffffff"
     bordercolor="#000000"
     borderopacity="0.25"
     inkscape:showpageshadow="2"
     inkscape:pageopacity="0.0"
     inkscape:pagecheckerboard="0"
     inkscape:deskcolor="#d1d1d1"
     inkscape:zoom="3.809375"
     inkscape:cx="34.388843"
     inkscape:cy="34.257588"
     inkscape:window-width="1366"
     inkscape:window-height="678"
     inkscape:window-x="0"
     inkscape:window-y="28"
     inkscape:window-maximized="1"
     inkscape:current-layer="layer2" />
  <g
     inkscape:groupmode="layer"
     id="layer1"
     inkscape:label="Layer 1"
     transform="scale(1,1.022651)">
    <rect
       style="fill:#ffffff;fill-opacity:1;stroke-width:0.988863"
       id="rect1"
       width="80"
       height="78.228058"
       x="0"
       y="0" />
  </g>
  <g
     inkscape:groupmode="layer"
     id="layer2"
     inkscape:label="Layer 2">
    <text
       x="39.684681"
       y="24.320887"
       fill="#c88a2b"
       font-family="Lato, 'Liberation Sans', sans-serif"
       font-size="18px"
       font-weight="700"
       text-anchor="middle"
       dominant-baseline="central"
       id="text1"
       style="font-size:45.3543px;line-height:0.8"><tspan
         sodipodi:role="line"
         id="tspan1"
         x="39.684681"
         y="24.320887"
         style="font-size:45.3543px;line-height:0.8">CM</tspan><tspan
         sodipodi:role="line"
         id="tspan2"
         x="39.684681"
         y="60.604328"
         style="font-size:45.3543px;line-height:0.8">RT</tspan></text>
  </g>
</svg>
```

## Example 1 of png vs.svg

LibreOffice Writer accepts images of types .png and .svg. The follow is a screenshot of a LO Writer document that has both files as they were originally and as they are stretched to fill the width or the page.

![a4_svg_demo_1](images/logo/a4_svg_demo_1.png)

Demo 2

![a4_svg_demo_2](images/logo/a4_svg_demo_2.png)
