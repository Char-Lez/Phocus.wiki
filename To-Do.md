Lots of things need to be done, here is a list of a few of them:
* The "command" cookie is universal, and needs to be application specific
* The top level file should be able to include "phocus.php" and have it run from there so we don't have to copy the file all the time and to make updating/maintenance much easier
* The requirement to have `public function authenticate_id_password($ID, $password)` is the result of assuming authentication is required.  This should be per command as it's perfectly reasonable for some parts of an application to be completely open to the public.