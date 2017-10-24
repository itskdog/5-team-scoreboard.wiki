# Troubleshooting

## Scoreboard showing on wrong screen / not appearing
If this happens, you may need to adjust the following line in the program using the Processing 3 editor and re-export it using File -> Export Application.
    ```processing
    void setup(){
        fullScreen(1);
        // some other code
    }
    ```
and change the `1` to the number of the screen you want it displayed on. This can vary depending on your graphics card. Use the "Play" button at the top of the editor to test it before you export. Make sure to copy `scores.csv` into the source code folder.