<h3>Naming Variables:</h3> 
<div>We are using CamelCase.</div>
<div>Names should be descriptive enough so you don't have to leave comments in the code. Names should explain whats going on.</div>

<h3>Importing modules:</h3> 
<div>First external modules like react, mobx, then modules from project.</div>
<div>Example: </div>
<pre>import { toJS } from "mobx";<br></br>
import Chart from "./components/Chart";</pre>

<h3>SOLID:</h3>
<div>SRP -> Single Responsibility principle</div>
<div>Each module should have one and only one function and reason to change.</div>
<div>As modules depend on each other, it should be directly connected/intertwined with only one module.</div>
<div>DRY -> DO NOT REPEAT YOURSELF</div>
<div>The most important rule, that should be our guiding star.</div>
<div>The code should be written in a reusable components, so instead of repetition, we can just import once written module to fight redundancy of data.</div>
<h3>Testing</h3>
<div>For each new component we are writting tests that checks if it fulfills its specific task. Before committing changes, we are running tests by using command:
<pre>npm test</pre>

<h3>Good to know literature:</h3>
<div>Clean Code by Robert C. Martin</div>
<div>Test Driven Development by Kent Beck</div>
<div>Clean Architecture by Robert C. Martin</div>