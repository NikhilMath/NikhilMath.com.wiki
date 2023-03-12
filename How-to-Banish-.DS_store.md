##### Step 1 (Do this if you already have .DS_Store in your folder, if you don't have .DS_Store in your file and you're just being prevenative skip to step 2)
To remove existing .DS_Store files from the repository:
`find . -name .DS_Store -print0 | xargs -0 git rm -f --ignore-unmatch`

##### Step 2
Add this line: `.DS_Store` to the file .gitignore, which can be found at the top level of your repository (or create the file if it isn't there already). You can do this easily with this command in the top directory: