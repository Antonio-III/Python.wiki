# Description

Extracts page/s from an inputted PDF writes it into a new PDF file.

# How to use

1. Running the app will prompt you 3 separate inputs: 
	1. Path to PDF file you want to get pages from.
	2. Page or pages you want to extract from the PDF. Write the pages in 1-index a la the pages you see when you scroll through the file. If you want to extract multiple pages, separate them in a comma.
	3. Path to PDF file that will contain the pages you want to extract. If you just write `file.pdf`, it will write the file in the current directory as the script. writing `dir/to/file.pdf` allows for custom directory.

The paths to the PDF file can contain leading and trailing quotation marks (`'`, `"`). This is because Windows adds the quotation marks, so the program just removes them while making it a valid input.

After giving valid inputs for the 3 prompts, the program will output some feedback to the user -- it is just there so the user does not feel like the script does nothing in the background -- and finally tells the user the process has been completed and where to find the outputted file.  