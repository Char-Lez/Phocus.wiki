Getting Started with Phocus is fairly straight forward.

**Step 1:** [[install]] Phocus

This will, among other things, leave you with a directory structure that looks like this:
`        /classes/`
        `/classes/_core/`
        `/classes/_library/`
        `/public_html/`
        `/templates/`
        `/templates/_core/`


**Step 2:** Create your application phocus file

*In the directory `/public_html/` create a file with the name of your application.
*Copy the content of `phocus.php` into this file. (See [[To Do]], this needs to be fixed)

This is the public executable and does not need to be modified in any way, but must be present for Phocus to work.


**Step 3:** Create your application class file

*In `/classes/` create a file with the exact same name as your application
*Inside this file you must create a class with the same name as the application that extends phocus_application
*Also create `public function authenticate_id_password($ID, $password)`  (See [[To  Do]])


**Step 4:** Configure the ini file

*From your favorite web browser run the application.

This should show the standard `.ini` file editor.
Make your edits.
Do your testing.

When you're satisfied the `.ini` file is correct proceed to step 5


**Step 5:** Write the DISPLAY command

*Edit the application class file again and add `function public function DISPLAY()`


Congratulations, you're finished.

Below is an example application called "Hello".  It doesn't do anything except display "Hello".  Use this as a guide.

        // hello.php
	//
	//
	class hello extends phocus_application
	{
		public function authenticate_id_password($ID, $password)
		{
			try
			{
				//////////////////////////
				// Check argument count //
				//////////////////////////
				//
				$arg_count=func_num_args();
				confirm_args($arg_count, 2);
				//
				//
				confirm_string($ID);
				confirm_string($password);
				//
				//
				$authenticate=FALSE;
				//
				if ($ID==='CHAR-LEZ')
				{
					if ($password==='foobar')
					{
						$authenticate=TRUE;
					}
				}
				//
				return $authenticate;
			}
			catch (Throwable $e)
			{
				throw new phocus_fault('Could authenticate ID / PASSWORD', origin(), $e);
			} // try
		} // authenticate_id_password()
		//
		//
		public function DISPLAY()
		{
			try
			{
				//////////////////////////
				// Check argument count //
				//////////////////////////
				//
				$arg_count=func_num_args();
				confirm_args($arg_count, 0);
				//
				//
				return "Hello";
			}
			catch (Throwable $e)
			{
				throw new phocus_fault('Could not DISPLAY', origin(), $e);
			} // try
		} // DISPLAY
	} // hello

