# Create your PAT

[Instructions here](https://happygitwithr.com/github-pat.html)
 
# Add the PAT to your `r_envrion` file

Once you have your personal access token, from a console window you can type 

`usethis::edit_r_environ()`
 
to open your .Renviron file. Then add this line: 

`GITHUB_PAT= pasteYourTokenHere` 

Note that .Renviron is just a text file, so you can edit it directly as well.

# Deleting password authentication (if necessary)

```
install.packages("gitcreds")
library(gitcreds)
gitcreds_set()

select  "replace these credentials"
Put in your PAT.
Restart R.
```