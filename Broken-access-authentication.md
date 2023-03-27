Our application has no access validation. There are some pages that are not listed (take a look at [this wiki article](https://github.com/githiago-f/sql-injection/wiki/Web-crawler-or-%22Spider%22)), but they don't have any authorization validation. It means that anyone can access and modify resources that don't belong to them.

## 🖱️ Hands on

### Find some pages

You can use a spider or try a more unconventional form of search (like using the robots.txt file, if you will) to find and explore this vulnerability of access... You will find that there is no validation of access for the current user access level or any other common access verification (like ownership), it means that you can access data that isn't yours, and view information that should be accessible only for the administrator.

### Fix it

You can update the security policy of the application and use it to implement a valid ACL (access control list) with [acl.js](https://www.npmjs.com/package/acl) for example.

It's interesting to implement a [role-based policy](https://en.wikipedia.org/wiki/Role-based_access_control) also, so you can address a user as "admin" or "consumer" so they can access only their part of the information.
