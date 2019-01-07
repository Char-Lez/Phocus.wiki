Getting Started with Phocus is fairly straight forward.

Once you have installed the code, you create your application.

in ./public_html/ create a file.  For example: application.php
Copy the content of phocus.php into this file. (See To Do, this needs to be fixed)
This is the public executable and does not need to be modified in any way.

Then in ../classes/ create a file with the exact same name.
Inside this file you must create a class with the same name as the executable

Example:
class letter extends phocus_application

In this class create the function public function authenticate_id_password($ID, $password)

From your favorite web browser run the application.  This should show the standard .ini file editor.  Make your edits.  Do your testing.

When you're satisfied the .ini file is correct, edit the application class file again and add this function public function DISPLAY()


<?php // application.php
	//
	//
	class application extends phocus_application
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
	} // letter
?>

