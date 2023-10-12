* Line 1: This line selects and applies styles to three elements: the element with the id "root" and the HTML and body elements.
* Line 2: This line sets `margin` to 0.
* Line 3: This line sets `padding` to 0.
* Line 4: This property sets the height of the selected elements to 100vh, which is 100% of the viewport height. This ensures that the HTML and body elements take up the full vertical height of the viewport.
* Line 5: This property sets the box-sizing model to "border-box." This model includes the element's padding and border in its total width and height, ensuring more predictable and consistent sizing for elements.
* Line 8: This selector targets HTML elements with the class name "app."
* Line 9: Sets the height of the "app" elements to 100% of their parent's height, ensuring they take up the full vertical space.
* Line 10: Defines the background for the "app" elements. It consists of a linear gradient overlay and an image (city.jpg). The gradient provides a semi-transparent dark overlay to the background image.
* Line 11: This property ensures that the background image is scaled to cover the entire element, preserving its aspect ratio.
* Line 12: Centers the background image both horizontally and vertically within the "app" elements.
* Line 13: Turns the "app" elements into a flex container, enabling the use of flexbox layout for its child elements.
* Line 14: Horizontally centers the child elements within the flex container.
* Line 15: Vertically centers the child elements within the flex container.
* Line 16: Sets the text alignment within the "app" elements to center, ensuring that text content is centered horizontally.
* Line 19: This CSS rule targets elements with the class "card."
* Line 20: Sets the background color of the "card" elements to "whitesmoke."
* Line 21: Sets the width of the "card" elements to 40% of their parent container's width.
* Line 22: Sets the height of the "card" elements to 20% of their parent container's height.
* Line 23: Makes the "card" elements use a flex layout, which is useful for aligning and distributing elements within them.
* Line 24: Aligns the child elements of the "card" vertically in the center.
* Line 25: Specifies that the child elements should be stacked vertically, creating a column layout.
* Line 26: Rounds the corners of the "card" elements with a border radius of 25 pixels, giving them a rounded appearance.
* Line 27: Adds padding inside the "card" elements, equivalent to 2% of their width/height, which creates spacing between content and the card's edges.
* Line 28: Applies a box shadow with a horizontal offset of 10 pixels and a vertical offset of 10 pixels. The color and spread of the shadow are not specified, so it uses the defaults.
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
```css
1 #root, html, body {
2  margin: 0;
3  padding: 0;
4  height: 100vh;
5  box-sizing: border-box;
6 }
7
8 .app {
9  height: 100%;
10  background: linear-gradient( rgba(0, 0, 0, 0.3), rgba(0, 0, 0, 0.3) ), url('./images/city.jpg');
11  background-size: cover;
12  background-position: center;
13  display: flex;
14  justify-content: center;
15  align-items: center;
16  text-align: center;
17 }
18
19 .card {
20  background: whitesmoke;
21  width: 40%;
22  height: 20%;
23  display: flex;
24  align-items: center;
25  flex-direction: column;
26  border-radius: 25px;
27  padding: 2%;
28  box-shadow: 10px 10px;
29 }
30
31 .heading {
32  display: flex;
33  align-items: center;
34  height: 582px;
35 }
36
37 .button {
38  position: relative;
39  outline: none;
40  text-decoration: none;
41  border-radius: 50px;
42  display: flex;
43  justify-content: center;
44  align-items: center;
45  cursor: pointer;
46  text-transform: uppercase;
47  height: 200px;
48  width: 210px;
49  opacity: 1;
50  background-color: #ffffff;
51  border: 1px solid rgba(22, 76, 167, 0.6);
52 }
53  
54 .button span {
55  color: #164ca7;
56  font-size: 12px;
57  font-weight: 500;
58  letter-spacing: 0.7px;
59 }
60  
61 .button:hover {
62  animation: rotate 0.7s ease-in-out both;
63 }
64  
65 .button:hover span {
66  animation: storm 0.7s ease-in-out both;
67  animation-delay: 0.06s;
68 }
69  
70 @keyframes rotate {
71  0% {
72    transform: rotate(0deg) translate3d(0, 0, 0);
73  }
74  25% {
75    transform: rotate(3deg) translate3d(0, 0, 0);
76  }
77  50% {
78    transform: rotate(-3deg) translate3d(0, 0, 0);
79  }
80  75% {
81    transform: rotate(1deg) translate3d(0, 0, 0);
82  }
83  100% {
84    transform: rotate(0deg) translate3d(0, 0, 0);
85  }
86 }
87  
88 @keyframes storm {
89  0% {
90    transform: translate3d(0, 0, 0) translateZ(0);
91  }
92  25% {
93    transform: translate3d(4px, 0, 0) translateZ(0);
94  }
95  50% {
96    transform: translate3d(-3px, 0, 0) translateZ(0);
97  }
98  75% {
99    transform: translate3d(2px, 0, 0) translateZ(0);
100  }
101  100% {
102    transform: translate3d(0, 0, 0) translateZ(0);
103  }
104 }  
105
106 @media only screen and (max-width: 600px) {
107  .card {
108      width: 80%;
109      height: 30%;
110  }
111 }
```