## ACL model consists of 4 entities:
### 1. AclClass - stores the fully qualified name of domain objects. It is made up of the package name and class name of the object.
* `String className` - the fully qualified name of the domain object.  

### 2. AclSid - stores the name of the users which can be a principal (like usernames john, james, mark) or an authority (like roles ROLE_ADMIN, ROLE USER, ROLE_ANYONE).
1. `Boolean principal` - a flag to indicate if the sid field is a username or a role.
2. `String sid` - the actual username (ie. john) or role (ie. ROLE_ADMIN).  

### 3. AclObjectIdentity - stores the actual identities of the domain objects. The identities are referenced via a unique id which is retrieved from other model tables.
1. `Long objectIdIdentity` - refers to the primary id of the domain object. The id is assigned from another model tables. Every domain object in the application needs to have a unique id.
2. `AclObjectIdentity parentObject` - refers to the id of the parent object if existing.
3. `AclSid ownerSid` - refers to the id field in the acl_sid. This is a reference to the username or role.
4. `AclClass objectIdClass` - refers to the id field in the acl_class. This is a reference to the fully qualified name of the class.
5. `Boolean entriesInheriting` - a flag to indicate whether the object has inherited entries.  

### 4. AclEntry - stores the actual permissions assigned for each user and domain object.
1. `Integer aceOrder` - refers to the ordering of the access control entries.
2. `Integer mask` - A bitwise mask to indicate the permissions. A value of 1 is equivalent to READ permission, 2 for WRITE, and so forth.
3. `Boolean granting` - a flag to indicate whether the mask should be interpreted as granting access or deny access.
4. `Boolean auditSuccess` - a flag to indicate whether to audit a successful permission.
5. `Boolean auditFailure` - a flag to indicate whether to audit a failed permission.
6. `AclObjectIdentity aclObjectIdentity` - refers to the id field in the acl_object_identity table.
7. `AclSid sid` - refers to the id field in the acl_sid table.