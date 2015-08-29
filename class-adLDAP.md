Principal Class to init the Framework. 
This class inherits from [[class adUtils]]

###\__init__(self,dcs,username,password,basedn=None)
Method constructor. Call to the self.connect() method to bind the LDAP connection.
- Params:
 * (List)dcs : Domain Controller list.
 * (String)username : username to Active Directory ldap connect
 * (string)password : the username password
 * (string)basedn : minimun dcs to ldap connection must be work.
- Return: None
- Attributes: None

###\__del__(self):
Method destructor. Call the python ldap ubind_s method to unbind the LDAP connection
- Params: None
- Return: None
- Attributes: None

###getController(self):
Method to get random DC from domainControllers attribute. It is called from self.connect() method and initialize the self.controller attribute.
- Params: None
- Return: None
- Attributes: self.controller

###connect(self):
Method to configure minimun ldap parameters and create bind connection. It is called from self.\__init__() method.
- Params: None
- Return: (Boolean) If True then success bind and valid credentials, else, not success bind or invalid credentials.
- Attributes: None

###authentication(self):
Method to create bind connection and valid self.username and self.password credentials. 
- Params: None
- Return: (Boolean) If True then success bind and valid credentials, else, not success bind or invalid credentials.
- Attributes: None

###getADmaxPwdAge(self):
Method to get [Max-Pwd-Age attribute value](https://msdn.microsoft.com/en-us/library/ms676863%28v=vs.85%29.aspx)
- Params: None
- Return: [[class adGenericAttr]]
- Attributes: None

###getDomainRID(self):
Method to get [RID value](https://support.microsoft.com/en-us/kb/305475) from principal DN ObjectSID
- Params: None
- Return: [[class ObjectSID]] instance
- Attributes: None

###users(self):
Property method to init adUsers class.
- Params: None
- Return: [[class adUsers]] instance
- Attributes: None

###computers(self):
Property method to init adComputers class.
- Params: None
- Return: [[class adComputers]] instance
- Attributes: None

###groups(self):
Property method to init adgroups class.
- Params: None
- Return: [[class adGroups]] instance
- Attributes: None

###objs(self):
Property method to init adObjs class.
- Params: None
- Return: [[class adObjs]] instance
- Attributes: None

###ous(self):
Property method to init adOUs class.
- Params: None
- Return: [[class adOUs]] instance
- Attributes: None