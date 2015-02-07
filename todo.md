# VideoAnalysis TODO page

1. add tracking markers with 'e'
1. store markers and rectsize in .vap, together with current bookmarks
1. more extensive error handling
1. no_track on fast-nav
1. read in .traj to see if decimal parts are written correctly
1. fix code from terminating when it reaches the end of the file
1. create sample video and MATLAB output using snooker data (credits: <https://www.youtube.com/watch?v=H3MLTWLzFcQ>)

***

1. store background model
1. store comprehensive state information (including current frame, bbox, etc.) in an .vap (video analysis project) file
1. toggle color mode
1. fix tracking to work on grayscale
1. fix bounding boxes to work on color
1. only track non-manually fixed frames (color code automatic vs human tracked frames?)
1. 

## Key bindings

numpad for navigation; 5 saves bookmark, 2 and 8 jump between bookmarks; 0 go to most recent bookmark

ESC - exits the program or cancels the tracker init routine
CTRL + left mouse - define processing bounding box
g - starts tracker init
T - toggle tracking on/off
SPACE - toggles background learning model
? - prints on screen tips
I - prints frame info
HOME - goto first frame
END - goto last frame
P - toggle pause (unless it's a live video feed :D )
+ - increase morphological element size
- - decrease morphological element size
[ - previous bookmark
] - next bookmark
m - mark bookmark
b - compute background image on/off