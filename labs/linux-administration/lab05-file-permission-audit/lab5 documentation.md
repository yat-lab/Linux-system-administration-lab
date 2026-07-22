# Linux File Permission Audit Lab

## Objective
Learn how to manage file permissions using Access Control Lists (ACLs) by creating users, assigning user-specific permissions to a file, and verifying the resulting ACL entries.

## Commands Used

```bash
sudo useradd Bob
sudo useradd Alice
sudo useradd Charlie

touch practiceFile

setfacl -m u:Bob:rw practiceFile
setfacl -m u:Alice:rw practiceFile
setfacl -m u:Charlie:r practiceFile

getfacl practiceFile
```

## Results

- Created three user accounts:
  - `Bob`
  - `Alice`
  - `Charlie`
- Created a file named `practiceFile`.
- Assigned ACL permissions:
  - Bob: Read and Write (`rw-`)
  - Alice: Read and Write (`rw-`)
  - Charlie: Read Only (`r--`)
- Used `getfacl practiceFile` to verify the ACL entries and confirm that the permissions were correctly applied.

## Summary

This lab demonstrated how to manage file permissions using Linux Access Control Lists (ACLs). The `setfacl` command was used to assign user-specific permissions beyond the standard owner, group, and others model, while `getfacl` verified the resulting ACL configuration. ACLs provide more flexible access control and are commonly used when multiple users require different permission levels on the same file.