A org.osiam.resources.scim **User** Object holds all relevant data from a User.
A User can be build by using his Builder

```
User user = new User.Builder()
                 //all need variables
                 .build();
```

To explain all getter and setter we use a 


```
User user;
```

object to explain all getter and a 


```
User.Builder builder;
```

object to explain all setter.

### Activ

Shows or sets if the actual User is active. Like this you don't have to delete a User which is not active anymore.

**GET:**
```
boolean isActiv = user.isActive();
```

**SET:**
```
builder.setActive(true);
```

### Address

Address List of the actual User


**GET:**
```
List<Address> addressList = user.getAddresses();
      Address firstAddress = addressList.get(0);
      String country = firstAddress.getCountry();
      AddressType type = firstAddress.getType();
      //...
```

**SET:**
```
Address newAddress = new Address.Builder()
            		.setCountry("example Country")
            		.build();
List<Address> addresses = new ArrayList<>();
addresses.add(newAddress);
builder.setAddresses(addresses);
```

The possible Address Types are

> WORK, HOME, OTHER

### DisplayName

**GET:**
```
user.getDisplayName();
```

**SET:**
```
builder.setDisplayName("example DisplayName");
```

### Emails

**GET:**
```
List<Email> emailList = user.getEmails();
     Email firstEmail = emailList.get(0);
     String value = firstEmail.getValue();
     EmailType type = firstEmail.getType();
     //...
```

**SET:**
```
Email newEmail = new Email.Builder()
            .setValue("max@example.com")
            .build();
List<Email> emails = new ArrayList<>();
emails.add(newEmail);
builder.setEmails(emails);
```

The possible Email Types are

> WORK, HOME, OTHER

### Entitlement

**GET:**
```
List<Entitlement> EntitlementlList = user.getEntitlements();
Entitlement firstEntitlement = EntitlementlList.get(0);
String value = firstEntitlement.getValue();
String type = firstEntitlement.getType();
//...
```

**SET:**
```
Entitlement newEntitlement = new Entitlement.Builder()
            	.setValue("your Entitlement")
            	.setType("your Type")
            	.build();
List<Entitlement> entitlements = new ArrayList<>();
entitlements.add(newEntitlement);
builder.setEntitlements(entitlements);
```

**GET:**
```

```

**SET:**
```

```