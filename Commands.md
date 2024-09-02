1. Encode the message in the image

```
python PixelGhost.py -e -i INPUT.png -m "PUT YOUR MESSAGE HERE" -o OUTPUT
```

2. Encode the `.txt` file in the image

```
python PixelGhost.py -e -i INPUT.png -f FILE.txt -o OUTPUT
```

3. Decode the message from the image without **_-s_** argument

```
python PixelGhost.py -d -i OUTPUT.png
```
* It show the hidden message on the console.
* When console is closed then the message disappeared.

4. Decode the message from the image with **_-s_** argument

```
python PixelGhost.py -d -i OUTPUT.png -s OUTPUT_FILE
```
* It save the hidden message on the system in `.txt` file.

# Replace

1. _INPUT_ with actual image name.
2. _PUT YOUR MESSAGE HERE_ with actual message.
3. _OUTPUT_ with actual modified image name.
4. _FILE_ with actual `.txt` file name.
5. _OUTPUT_FILE_ with actual hidden message file name.