Each method comes with three main sections:
1. Documentation
1. Exception Handling
1. Code

# Documentation
My foundation suggests that you use the [JavaDoc](https://en.wikipedia.org/wiki/Javadoc) standard.

# Exception Handling
Best practice is to put all executable code into a structure that will catch all thrown Exception, Error or [[fault]] objects and gracefully handle them.  In general, all you need to do is properly link the $previous_exception and my foundation will properly maintain the exception stack and, if appropriate, display it.

<pre>try
{
  // CODE HERE
}
catch (Throwable $previous_exception)
{
  throw new fault('Exception message', 'Exception Data', $previous_exception);
} // try
</pre>

# Code
When creating a public method's code it is best to keep in mind this simple forumula:
* Input
* Process
* Output

### Input
The input stage is where you collect all the data your process will need.  Because this data may come from untrusted sources the best practice is to confirm the method received the expected data.  At each step you will remove ambiguity, and thus errors.  It is import to note our only goal is to collect all the information needed, but not to attempt to interpret it or perform computations upon it.

The input stage consists of these possible steps:
1. Confirm global types
1. Confirm global values are "reasonable"
1. Confirm argument count
1. Confirm argument types
1. Confirm argument values are "reasonable"
1. Confirm server elements exist
1. Confirm server elements are "reasonable"
1. Load information from files
1. Confirm file information is "reasonable"
1. Load information from a database connection
1. Confirm database information is "reasonable"

**NOTE:** The word reasonable does not mean the data is correct, only that it will not [[crash]] the application

### Process
The process stage will consist of all the interpretation and computation needed to accomplish the goal of the method.  The process is generally divided into two stages:
1. Interpret values
1. Compute results

Interpreting values generally means changing types or formats to facilitate the next stage.

**NOTE:** There are no absolute rules to how you write the process section of a method.  This is where the programmers discipline, experience and creativity must be applied most rigorously.

### Ouput
The output stage is simply where you take the final product of the process stage and format properly for the output of this process.  The goal is to return a finished product that can be immediately used by follow on methods, if possible.


# EXAMPLE
<pre>
/**
* JavaDoc documentation here
*
* @param $data [string]
*/
public function SOMETHING($data)
{
  try
  {
    // INPUT
    // - Global declarations go here if any
    //
    confirm_string($data);
    //
    // Load a template
    $template=new template('foo.tem');
    //
    //
    // PROCESS
    $data=strtoupper($data);
    $template->token_add('data', $data);
    //
    //
    // OUTPUT
    // - Save data to a file here
    //
    // - Save data to the database here
    //
    // - Send data to the output stream here (See the [[print once]] principle)
    //
    // - Send data back to the caller
    return $template->render();
  }
  catch (throwable $previous_exception)
  {
    throw new fault('What went wrong', 'Useful debugging data', $previous_exception);
  } // try
} // SOMETHING()</pre>