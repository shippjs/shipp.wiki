# Favicons

Favicons have become extremely convoluted, due primarily to lack of standards, and ever-changing devices. For extensive information, see Mathias Bynens' great [write-up](https://mathiasbynens.be/notes/touch-icons).

There are four categories we target:  
1. Browser tab icons: use the traditional favicon.ico.  
2. Apple touch icons: we use 192x192 for all sizes.  
3. Android-style rel="icon": we use 192x192 for all sizes.  
4. Microsoft tiles: we again we 192x192 for all sizes except 310x310 square and 310x310 wide.  

We end up with four files, two of which will be used 95% of the time. We then focus on shrinking these files as much as possible by reducing colors.

To generate the favicon, do the following. Use your 192x192 icon on https://iconverticons.com/online/. Download the 5 pngs. Shrink each using ImageAlpha: you can often use 32 colors or less. Finally, use ImageMagick to package them:

```
convert 16x16.png 24x24.png 32x32.png 48x48.png 64x64.png favicon.ico
```

For more techniques, see:
http://stackoverflow.com/questions/4354617/how-to-make-get-a-multi-size-ico-file
http://www.imagemagick.org/Usage/thumbnails/#favicon