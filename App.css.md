* Line 1: This line selects and applies styles to three elements: the element with the id "root" and the HTML and body elements.
* Line 2: This line sets `margin` to 0.
* Line 3: This line sets `padding` to 0.
* Line 4: This property sets the height of the selected elements to 100vh, which is 100% of the viewport height. This ensures that the HTML and body elements take up the full vertical height of the viewport.
* Line 5:
* Line 6:
* Line 7:
* Line 8:
* Line 9:
* Line 10:
* Line 11:
* Line 12:
* Line 1:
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