# Common Issues in Parse

## Begin with proper ACLs

Parse takes its [access control lists](https://parse.com/docs/android_guide#users-acls) very seriously--every object has public read and _owner-only_ write access by default. If you have multiple users adding data to your Parse application and they are not all part of the same [role](https://parse.com/docs/android_guide#roles), it's possible that data created by one user cannot be modified by another. The error message is rather cryptic:

```
exception: com.parse.ParseException: object not found for update
```

Review related threads [here](https://parse.com/questions/comparseparseexception-object-not-found-for-update-error-when-the-object-exists), [here](https://www.parse.com/questions/android-object-not-found-for-update) and also [here](https://parse.com/questions/how-to-update-objects-in-android).

**Note**: It may **not** be possible to fix the ACLs manually for all rows in Parse DB and they keep reverting to their original values.

### Solution

1. Define a new role with desired read and write access.
2. Add users to this role. Note that these are one-time calls.

```java
final ParseACL roleACL = new ParseACL();
roleACL.setPublicReadAccess(true);
final ParseRole role = new ParseRole("Engineer", roleACL);
 
final ParseQuery<ParseUser> userQuery = ParseUser.getQuery();
userQuery.findInBackground(new FindCallback<ParseUser>() {
   @Override
   public void done(List<ParseUser> parseUsers, ParseException e) {
      if (e == null) {
         for (final ParseUser user : parseUsers) {
            role.getUsers().add(user);
         }
 
         role.saveInBackground(new SaveCallback() {
            @Override
            public void done(ParseException e) {
               if (e == null) {
                  Log.d("debug", "Saved role " + role.getName());
               } else {
                  Log.d("debug", "Couldn't save role " + e.toString());
               }
            }
         });
      } else {
         Log.d("debug", "Couldn't get users " + e.toString());
      }
   }
});
```