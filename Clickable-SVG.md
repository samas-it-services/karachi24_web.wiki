This is the official guide to how we made our clickable image.
Sample Code -  
```html
    <body>
    <map name="infographic">
        <area shape="rect" coords="230,360,622,470"
          href="https://google.com"
          target="_blank" alt="Mozilla" />
        </area>
        <area shape="rect" coords="490,60,550,370"
          href="https://google.com"
          target="_blank" alt="Mozilla" />
        </area>
    </map>
    <img usemap="#infographic" src="./karachi_wordcloud_1.png" alt="Karachi 24 clickable image" />
    </body>```

1. The First step is to add your image to your repository
2. Create a body tag, and a map as well as an image tag inside of that.
3. Inside the map tag, create as many area tags as you would like. The area tag defines the clickable area. 
4. The attributes that should be included in the area tag for it to render properly are as follows, 
* shape- can be set to rect, poly, circle
* coord - relate to the shape, for a rect it is used in this notation; (x1,y1,x2,y2)
* href -the link where u want it to lead you
5. Don't get frustrated, takes a lot of time to create.