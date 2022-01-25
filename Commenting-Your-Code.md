C# comments are written either on one line with a double slash (`// Comment`)
or on multiple lines with a slash and asterisks
```
/** Multi
* Line
* Comment
*/
```
Comments help readers understand your code. At the very least, you should put a comment above the classes and methods you write containing your name and when you wrote that code.
# XML Comments
C# supports XML comments. If you know XML, this will be familiar to you. XML comments allow IDEs like VSCode to use Intellisense and show field documentation whenever that field is hovered anywhere in the code.

To use an XML comment use a triple slash on multiple lines before a method, field, or class.<br>
* Use `<summary></summary>` to give a description of what the method/class/field does.<br>
* Use `<param name="[PARAMETER NAME]"></param>` to give a description of each parameter of a method.<br>
* Use `<returns></returns>` to describe what a method returns.<br>
### Example:
```
/// <summary> 
/// Gives people an example of how
/// to write XML comments in c# 
/// </summary>
/// <param name="userName">The name of the team member to teach</param>
/// <returns>A bool, whether or not the team member successfully learned XML comments</returns>
public bool TeachXMLComments(string userName)
```

