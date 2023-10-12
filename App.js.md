```javascript
1 import React from 'react';
2 import axios from 'axios';
3 import './App.css';

5 class App extends React.Component {
6  state = {
7    advice: '',
8  }

10  componentDidMount() {
11    this.fetchAdvice();
12  }

14  fetchAdvice = () => {
15    axios.get('https://api.adviceslip.com/advice')
16      .then((response) => {
17        const { advice } = response.data.slip;

19        this.setState({ advice });
20      })
21      .catch((error) => {
22        console.log(error);
23      });
24  }

26  render() {
27    return (
28      <div className="app">
29        <div className="card">
30          <h1 className="heading">{this.state.advice}</h1>
31          <button className="button" onClick={this.fetchAdvice}>
32            <span>GIVE ME ADVICE!</span>
33          </button>
34        </div>
35      </div>
36    );
37  }
38 }

40 export default App;
```