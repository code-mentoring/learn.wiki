# Working with issues

## ❗️This is a very important step for all PRs ❗️

**When creating a new PR:**
- A title relevant to what you fixed
- Include `Fixes #NUMBER_OF_THE_ISSUE` in the description of the PR.
- The number of the issue it’s linked to (if it fixes multiple issues, tag these too).   
- Bullet points on what was added/fixed/changed in the description of PRs.   

Once it is created, a maintainer :billed_cap:  needs to be requested to review

## ✅ Good PR example

Title: **feat: login testing**
```
- Fixes #100      (when you press #, it gives you an autocomplete)
- Added tests for `login` mutation
- Added handler functions for success and fail.   
- Deleted dummy functions
```

## ❌ Bad PR example

Title: **some_changes**
```
- Fixed tests.     (What tests?? What issue # was it??)
- General changes. (What changes?? Be specific)
```

---

##  Why are we doing this ❓ 
**That's a great question!**.   
It links everything together and closes the original ticket which means it will automatically move the issue on the project board, and close it once the PR is merged. And then you will be able to see the finished issues on the **closed** board.      
       
Please be careful when you link #, we are fixing the #issues not #PRs 🙂    
***When you create a PR, you’re essentially saying, “This is ready to be merged in, and I want feedback”***