# Issue 15425 - Field type="email" with multiple attribute cursor jumps to start

### Description
<p>This issue occurs when in a JSX email form input are added multiple email addresses (with commas separating them), then the cursor will have his position in the beginning of the input field.</p>
<p>Behaviour happens because some browsers converts the input string like "xpto, abc" to "xpto,abc" which will lead React to break when tries to set defaultValue property.</p>

![Issue behaviour](https://s3.gifyu.com/images/issue1.gif)

### Requirements
<p>As a User I want to add multiple e-mails <br/>
And want to have the cursor positioned at the end of the form input field <br/>
So I can add more e-mails separated with commas</p>

### Files
`packages/react-dom/src/client/ReactDOMInput.js`

### Design
<p>React handles the inputs to perform native look-alike behaviours, so the problem was that they perform a similar issue verification to input of number type, but not to multiple e-mails.</p>
<p>The trick here was to understand how they handle the number input and then perform the exactly same approach to multiple e-mails.</p>
<p>In terms of HTML properties/attributes when an input consists of multiple e-mails they have the input type of "email" and the "multiple" attribute, so that was the verification made.</p>

![Diagram](https://i.ibb.co/bbNK6pW/Screenshot-2019-05-12-at-13-34-26.png)

### Fix
**Code changed**

![Code changed](https://i.ibb.co/yRW0krb/Screenshot-2019-05-12-at-13-24-19.png)

**Final result**

![Final result](https://s3.gifyu.com/images/issue-1-fix.gif)

---

