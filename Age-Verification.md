Several jurisdictions have implemented age verification laws.  The requirements vary greatly.  At this time, we can only comply with a subset of these due to cost, resources and reasonable asks. For others, we've put up a ban on them. 

Places with age verification:
US - CA/CO/IL (ask age)  
US - UT/TX/LA (mobile os with ID/CC) 
Brazil - ID-based, more restrictive requirements, but unclear on how they apply to us. 
US - NY (not passed yet, ID-based)  

MidnightBSD is not designed for phones or tablets, so we don't believe the laws in UT/TX/LA apply.  

NY has a broad OS proposal, which could be a serious threat to computing.  We hope this doesn't pass. 

The CA law we've been trying to implement but things are still in flux with slight changes in IL and CO.  

[Research on Age Verification laws](https://docs.google.com/document/d/1_NKq0bpN1pOrMpHePuilJY7saXqXqhss6LwPTC6nSto/edit?usp=sharing)

Here's what we have:
aged(8)  - daemon using sqlite3 to store data writable by root.  

agectl(8) returns age range over a local socket for the current user. A string of -1,-1 for nothing, 18,-1 for adults, -1,9 for younger kids, etc... 

libutil includes 3 new functions to manage age
```c
int *agev_get_age_bracket(const char *username);
int agev_set_age(const char *username, int age);
int agev_set_dob(const char *username, const char *dob);
```

adduser added an age field that's optional for now.  If you don't set it, it's a more restrictive/unknown response for apps 

You can turn off the daemon in other jurisdictions, which means no response or -1 back from various methods.  We're considering some kind of way to mark your jurisdiction so it can apply the correct laws (or none at all if it doesn't apply to you)  

