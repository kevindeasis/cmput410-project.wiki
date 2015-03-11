###Author: 
Stores custom data related to users

| Column | Data Type | Purpose |
| :----- | :-------- | :------ |
| User | user object | links back to Django users |
| github_username | char | used for github integration (not implemented) |
| approved | boolean | used to check if user has been approved by an admin |