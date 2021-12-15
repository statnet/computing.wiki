Note:  these things do change over time, so if the links are broken, let @martinamorris know.

# Create your PAT

2 ways to do this:

1. On GitHub [Instructions here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)

2. With the `usethis` package [Instructions here](https://happygitwithr.com/https-pat.html?q=github%20pat#get-a-pat)

# Store your PAT

The easiest way to add the GIT credentials to your environment is to use one of the credential manager packages, because the protocols keep changing, and the packages will usually keep current so you don't need to.

Using the `gitcred` package [Instructions here](https://happygitwithr.com/https-pat.html?q=github%20pat#store-pat)

```
install.packages("gitcreds")
library(gitcreds)
gitcreds::gitcreds_set()
```

Add your PAT

# Modifying password authentication (if necessary)

PATs expire, and to replace yours you just need to repeat the process, and

```
gitcreds_set()
```

select  "replace these credentials"
Put in your PAT.
Restart R.