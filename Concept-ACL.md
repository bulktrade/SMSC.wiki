## ACL model consists of 4 entities:
### 1. AclClass - stores the fully qualified name of domain objects. It is made up of the package name and class name of the object.
* `String className` - the fully qualified name of the domain object.  

### 2. AclSid - stores the name of the users which can be a principal (like usernames john, james, mark) or an authority (like roles ROLE_ADMIN, ROLE USER, ROLE_ANYONE).
* `Boolean principal` - a flag to indicate if the sid field is a username or a role.
* `String sid` - the actual username (ie. john) or role (ie. ROLE_ADMIN).  

### 3. AclObjectIdentity - stores the actual identities of the domain objects. The identities are referenced via a unique id which is retrieved from other model tables.
* `Long objectIdIdentity` - refers to the primary id of the domain object. The id is assigned from another model tables. Every domain object in the application needs to have a unique id.
* `AclObjectIdentity parentObject` - refers to the id of the parent object if existing.
* `AclSid ownerSid` - refers to the id field in the acl_sid. This is a reference to the username or role.
* `AclClass objectIdClass` - refers to the id field in the acl_class. This is a reference to the fully qualified name of the class.
* `Boolean entriesInheriting` - a flag to indicate whether the object has inherited entries.  

### 4. AclEntry - stores the actual permissions assigned for each user and domain object.
* `Integer aceOrder` - refers to the ordering of the access control entries.
* `Integer mask` - A bitwise mask to indicate the permissions. A value of 1 is equivalent to READ permission, 2 for WRITE, and so forth.
* `Boolean granting` - a flag to indicate whether the mask should be interpreted as granting access or deny access.
* `Boolean auditSuccess` - a flag to indicate whether to audit a successful permission.
* `Boolean auditFailure` - a flag to indicate whether to audit a failed permission.
* `AclObjectIdentity aclObjectIdentity` - refers to the id field in the acl_object_identity table.
* `AclSid sid` - refers to the id field in the acl_sid table.

## Main theses:
1. Every User has unique username, which is used as SID property in ACL_SID table. One user must comply with one AclSid object. When new User is created, new row in ACL_SID table is created.
2. Every User has collection of Roles (GrantedAuthorities), which are using for providing access to resources.
3. Every Role object must comply with one AclSid object. When new Role is created, new row in ACL_SID table is created.
4. Every Domain class must comply with one AclClass object. When new Domain class is created, new row in ACL_CLASS is created.
5. Every object of domain class must comply with one AclObjectIdentity object. When new Domain class object is created, new row in ACL_OBJECT_IDENTITY table is created.
6. ACL_ENTRY table stores the actual permissions assigned for each user and domain object. One row is required per ACE; may require multiple rows for a single domain object. When User is granted with some permissions in relation to concrete Domain class object, new row in ACL_ENTRY table is created or existing is updated.
7. Username cannot start with 'ROLE' ignore case.
8. All actions related to ACL model are provided by custom logic.