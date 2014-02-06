# Migration from release 0.36 to 0.37
* All MultiValuedAttributes (Email, Role, Address, ...) extends the abstract class MultiValuedAttribute
* All Lists of the User are the concrete Type -> List<MultiValuedAttribute> -> List<Email>
* The field displayName of the Group could now only be set by the constructor
** Group.Builder().setDisplayName(displayName) -> Group.Builder(displayName)
* Role and X509Certificate have now also a type field