![POCRE-ERD-Final](https://user-images.githubusercontent.com/68777211/197575212-77ce3e4b-ad7a-47ce-b8ac-1e9dd1c49aa4.png)

1. There is a new creation_date field in the 'creations table'
2. A tag can belong to 1 or many creations (1 to many relations from 'tags' to 'creation' table)
3. A user can send 0 or many invitations (0 to many relation from 'users' to 'invitation' table)
4. A creation can have 0 or many materials (0 to many relation from 'creation' to 'material' table)
5. A user can create 0 or many materials (0 to many relation from 'user' to 'material' table)
6. A user can receive 0 or many invitations (0 to many relation from 'invitation' to 'users' table)
7. A user can create 0 or many creations (0 to many relation from 'user' to 'creation' table)
8. A user can create 0 or many litigations (0 to many relation from 'user' to 'litigation' table)
9. A litigation can have 0 or 1 material (0 or 1 relation from 'litigation' to 'material' table)
10. One litigation will always have one creation (1 to 1 relation between 'creation' and 'litigation' table)
