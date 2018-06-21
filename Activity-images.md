# How to add more than one image to your activity?

- Go to [imgur.com](http://imgur.com/) and click "New post".
- Upload your picture(s).
- Once your picture(s) is(are) ready, right click on it(them) and click "Copy Image Address".
    ![](https://i.imgur.com/tzuZtqh.png)
- Go back to the post you're creating and for each image, insert the following:
    - Replace "image description" with a short description of your image, without any special character
    - Replace "image url" with the URL you just copied

```
![image description][image url]
```

Example:

```
![Bandori Party logo](https://i.imgur.com/JzUdAI2.png)
```

## Frequent problems

- **Can't find "Copy Image Address" when I right click on an animated gif**
    
    1. Click the copy button next to its link, and paste that as the address in your markdown.
        ![](https://i.imgur.com/LopBTQ4.png)
    2. Paste it in your activity, as explained above.
    3. Modify the pasted link to add `i.` before imgur and `.gif` at the end. Example: `https://imgur.com/yaxSbcn` becomes `https://i.imgur.com/yaxSbcn.gif`

- **Image not showing**

    Make sure you copied the address of the image by right clicking on it and clicking "Copy Image Address". If you use the "Copy" button from imgur or the image address from the URL bar, it will **not work**.