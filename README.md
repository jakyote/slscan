# slscan
fix seams in high-dpi scans by stitching together offset passes


## Purpose:

Most home scanners that support 2400dpi scans have a common flaw due to the arrangement of their imaging sensors, that being small gaps between each sensor chip. These gaps are usually less than a pixel wide at resolutions below ~600dpi and therefore invisible, but can be a few pixels wide at the point of 2400dpi and results in visible vertical seamlines across the scanned images when viewing near full size. 

Most solutions to this problem involve stretching and distorting pixels to blend the gap and make it less noticeable, or simply ignoring it as they intend to downsize the original scan after some adjustments anyway, but for archival purposes these solutions are less than ideal, and i've personally found they interfere and cause further distortions when attempting to stitch together multiple scanned parts of an oversized document.

As an alternative solution, i realized we can use the panorama stitching tools i'm already working with to solve the problem itself. We simply need to take another scan of the same document or part slightly offset along the width of the scanner bar, then with two images of the same document with offset seams we can strip them apart at the seamlines and restitch both of them together into one, with the missing pixels from one pass filled in with the others and preserving every micrometer of the original document.

This is, of course, tedious to do manually, so I threw together this tool to automate much of the process using imagemagick and the Hugin panorama tools i was already using to stitch my scans. This is still pretty rough though and has little in the way of sanity checking inputs, read/write permissions, or overwriting existing files, so i recommend running with the `--dryrun` flag to see what it plans to do first and make sure it all makes sense. There's definitely a lot of optimizations that can be made in processing as well and other improvements and functions i want to add, but it does it's job for now and i've got some other projects that need to take priority atm so it might be awhile before i get to this again, so i'm pushing what i have for now in case it's useful for anyone else.


## Requirements:

- bash
- imagemagick
- hugin

Currently only tested in an Arch Linux based environment


## Process:

### 1. Acquire seamslist

First of all, you'll have to figure out where the seamlines are for _your_ scanner, i have an alternative driver for mine that attempts to fix this defect the other way (stretching pixels) that conveniently lists the pixel positions of the seams in it's calibration tool so i was able to simply use that. 

Unfortunately I don't know if there's a generic way to get this information about a connected scanner through libsane or some other common utility as i haven't had time to look into it yet, so you're gonna be on your own for that. You may simply have to resort to opening up a scan in an image editor and finding the seams yourself, they should all be about the same width at least (excluding the first and last strip which will probably be thinner to crop out the frame of the scanner bed) so once you've found a few it should be easier to find the rest.

Once you have your seamslist, add the full pixel width of your scan to the end of the list and save it to a file you can pass to `slscan-split` later. The values in the file should be in order and space or newline separated.


### 2. Scan offset pairs

Next you'll need to make your scans, if your scanner driver or scanning software tries to do it's own seam-correction you'll have to figure out how to disable that. Then simply take two scans of your document at a slight offset along the width of the scanning bar (should be the short edge of the scan bed), take the first one tucked squarely in the corner then the second after sliding the document just a bit along the short edge of the bed. 

For my scanner about a 1/4" works, this is about half the width of my thinner first and last strips and a third of the strips in the middle leaving plenty of overlap to stitch things back together. You'll have to experiment and/or do a bit of math to figure out what offset works best for you (remember 2400dpi means 2400px = 1", and the width of your strips is the width of your sensors).

You'll want to make sure your document is as flat and straight as possible for both scans, the stitching process can correct for some distortion from scanning warped/wrinkly documents and some rotation, but only so much, we want to give it as much help as possible to minimize distortions in the final stitch.


### 3. Slice images and generate hugin project file with slscan-split

We can now run slscan-split on our offset pair to split them into strips at the seams and prepare our hugin projects pto file.

Assuming we're running in the folder containing only our scans and seamslist file and want to output the strips and pto file in the same location we can simply run:

`slscan-split -S seamslist *.tif`

This will loop through and split each image into strips at the seamlines with imagemagick (leaving the original file alone), then pad the thinner strips with transparent pixels to match the width of the thickest strip (this ensures that hugin treats each strip as having the same "lens" and HFOV and doesn't try to adjust their relative size out of confusion) before generating a pto project file with the strips in their appropriate order to assist in control-point matching. To organize them properly the first image passed to slscan-split should be the pass tight to the corner followed by its offset pair, if for some reason your images are named backwards or you have more images in your working folder than the pair you want to strip, you'll have to pass them each specifically in order instead of globing them (ie: `slscan-split -S seamslist pass1.tif pass2.tif`).

You can pass the seamslist directly in the command line using lowercase `-s` instead of `-S`, ie: `-S "seam1 seam2 seam3 ..."`, this list can be space _or_ comma separated. There are other options to specify directories for finding the source images and outputting the strips and project file or disabling padding if desired, check the "Usage" section below or run `slscan-split -h` for details.


### 4. Configure and stitch scan with hugin + slscan-devr.assistant

Lastly we'll need to open the generated pto file with Hugin's panorama creator and align the strips before stitching. I've provided an assistant file that should automate most of the process with satisfactory results in my own testing, but depending on what your scanning it might still need some adjustments so i recommend checking Hugin's wiki and familiarizing yourself with it's workflow. The assistant file can be installed to ~/.local/share/hugin and will show up in Hugin's interface under "Edit ->User defined assistant ->slscan (devr)". You may need to change the Interface to "Advanced" or "Expert" to access that menu.

Before running the assistant you should go to the "Masks" tab and mask out the scanner lid at the edge of your scans so Hugin doesn't try to stitch that together as well which can mess everything up. Eventually i want to handle that automatically as well when generating the pto file but it's a little more complicated and i don't have time to sort it out the moment. (I believe i should be able to use imagemagick's compare function along with a clean scan of the scannerlid to determine where masks need to be applied.)

Then simply run the assistant and check the results in the previewer to make sure it turned out all right. If you're happy with it just go to the stitcher tab, select a panorama output (shouldn't matter which, we make no exposure adjustments as the scans photometrics should be fairly consistent anyway) and hit "Stitch!".

If the preview is messed up, unfortunately you're gonna have to sort it out on your own. If it's just a little bit off you can try running the assistant again, it will skip the control point generation step and just run the final control point cleaning and optimization steps, hopefully removing a few more errant points and improving the alignment. 


## Future Plans:

- detect and auto-mask scanner lid
- automatically find and record seamlines
- scanning assistant that can prepare stitching projects in the background while scanning more pages


## Usage:

```
slscan-split: stitch together offset 2400dpi scans to cleanly remove scanner seams

usage:  [<options>] -s <seam1,seam2,...> <img1 img2 ...>
   or:  [<options>] -s "<seam1 seam2 ...>" <img1 img2 ...>
   or:  [<options>] -S <seamsfile> <img1 img2 ...>

 [Options]

  -s|--seams         list of seam offsets to split images at, 
                       must end with the full width of the image
  -S|--seamsfile     import seams from the provided file, 
                       must end with the full width of the image
  -i|--imgdir        directory containing offset images to split, 
                       defaults to $PWD if not set
  -o|--outdir        directory to output split images, 
                       defaults to --imgdir if not set
  --ptodir           directory to output pto project file, 
                       defaults to --outdir if not set
  -f|--ptofile       name of the pto project file, 
                       defaults to the name of <img1> if not set
  -p|--pad           pad strips with transparent background to match widest, 
                       default behaviour
  -n|--no-pad        dont add any padding
  -q|--quiet         silent informative output
  --dryrun           dont actually do anything
```
