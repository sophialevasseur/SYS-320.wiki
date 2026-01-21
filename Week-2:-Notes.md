# Powershell cmdlets: 
* Cmdlets are native PowerShell commands, not stand-alone executables. Cmdlets perform an action and typically return a Microsoft .NET object
* PowerShell uses a Verb-Noun name pair to name cmdlets.
* The verb identifies the action that the cmdlet performs, and the noun identifies the resource on which the cmdlet performs its action
> Get-Help

> Get-Process

> Get-Service

### Student Notes: 
* Functions that have been written and can be returned 

# PowerShell cmdlets Properties: 
* Properties are members of the class that contain data. Different types of objects have different properties.
* To get the properties of an object, use the Get-Member cmdlet.
* The object Process returned from Get-Process cmdlet has a property called ProcessName which is a String type property.

***

* Do not expect the default view of a cmdlet to include every property.
* Get-Process displays only 7 properties (and extended properties)

***
<img width="525" height="135" alt="{734EC878-402C-49EB-92AE-E4871F972D0D}" src="https://github.com/user-attachments/assets/58bb7ab5-cd50-4298-823a-7fbc80122fc3" />

***

* To see the properties you want, you can use “Select”

***
<img width="621" height="216" alt="{7853A704-CF9A-4852-BD4C-62E483A49838}" src="https://github.com/user-attachments/assets/adb7d8d9-7ee7-4ff4-a4ac-5ed8acb46537" />

***

* To all the properties you, you can use “Select *”

***
<img width="499" height="375" alt="{CC4D7626-8A76-4B39-AE38-C8D9F1A1CD91}" src="https://github.com/user-attachments/assets/136cf611-45a3-4e5d-84f3-371d74e5a8ec" />

***

### Student Notes: 
* Features or properties to be returned
* 

# Powershell Extended Properties: 
* ScriptProperty: A property defined by script language whose value is the output of a script
* AliasProperty: Defines a new name for an existing property
* NoteProperty: Defines a property that has a static value

### Student Notes: 
* Not Naturally there
* Dynamic rather than static
* Things that are usually dynamic will be in extended properties

# Powershell cmdlet Methods:
* A "method" is a set of instructions that specify an action you can perform on the object returned by the cmdlet.
* Kill method for a Process Object returned by Get-Process cmdlet, terminates a process.

***
<img width="353" height="304" alt="{B2F59E3C-8043-42C3-937C-0D90344CD94E}" src="https://github.com/user-attachments/assets/94938adf-ebbc-4931-9d78-a99295f5ebce" />

***
* A "method" is a set of instructions that specify an action you can perform on the object returned by the cmdlet.
* Kill method for a Process Object returned by Get-Process cmdlet, terminates a process.
> $notepad = Get-Process notepad

> $notepad.Kill()

***
<img width="353" height="295" alt="{F1D448D7-CA96-41DD-94D4-7EF4816A24CA}" src="https://github.com/user-attachments/assets/2e608483-37eb-467f-9d71-00c848b9dd0f" />

***

### Student Notes: 
* Objects have functions
* Methods of the returned objects 


# Powershell Methods: 
* A method belongs an object. Not necessarily returned by a cmdlet. Consider the string object:

***
<img width="532" height="94" alt="{DA440638-5DB4-4855-90A5-B9DD4EDA4FF8}" src="https://github.com/user-attachments/assets/5924e82c-c6cb-422e-8f71-68c35400cc29" />

***

* The method “Replace” for the string object “This is CSI-230 course” is executed above.

***

* Cmdlets return a list of objects. This list on its own has methods and properties such as Count

***

<img width="333" height="112" alt="{DC3B4ED8-C766-4CFA-B5C0-BFE378E36E6B}" src="https://github.com/user-attachments/assets/ca60e625-6c79-44d2-a93f-293914c9483e" />

***

# PowerShell Where-Object
* PowerShell includes the $PSItem variable and its alias, $_, as automatic variables in script blocks that process the current object, such as in the pipeline.
* The $_ automatic variable represents each object that's passed to the Where-Object cmdlet. The first command uses the script block format, the second command uses the

***

<img width="692" height="132" alt="{E5714177-7EFF-4442-A0A1-6E0984593A00}" src="https://github.com/user-attachments/assets/d19f9a03-4b6b-4379-8271-c6e4f5791dba" />

***
<img width="694" height="355" alt="{C8D6D000-4E9C-4CC8-B7D2-9FEDD9388CFA}" src="https://github.com/user-attachments/assets/2568cf87-9431-4d67-9f38-b37cbc505d84" />

***

<img width="690" height="388" alt="{95DD1B0B-5FD4-4A67-A2F9-2DD76D356649}" src="https://github.com/user-attachments/assets/391346a8-a1a4-47bf-a290-1c1cc94ab889" />

***

# Custom Attributes for Output

***

<img width="672" height="281" alt="{A446960D-0F99-4A43-9B3D-981E5B8F7215}" src="https://github.com/user-attachments/assets/4454fdd7-ae18-4281-8a42-5dc0b7d8f08e" />

***

### Student Note: 
* If you are suing or it is important to use parentheses 
* Only process name and cpu will be returned


# PowerShell Switches: 

***

<img width="683" height="364" alt="{DB968969-428D-4999-9204-379310BE124F}" src="https://github.com/user-attachments/assets/6d054c5e-0f9a-4824-a5f4-8de320e27a43" />

***

### Student Note: 
* 

# Help
* Help command lets you get information:
* help *service* this will give you a list of items on "help" that contains the word "service"

***

<img width="529" height="377" alt="{47370CFB-23BE-4F5C-A0A4-3252AFA3E53B}" src="https://github.com/user-attachments/assets/1f909d55-91f9-43a2-8ea0-56a193889822" />

***

<img width="671" height="364" alt="{5F49CABD-7B82-4D5F-843A-3D887267D2CA}" src="https://github.com/user-attachments/assets/84848b66-a93c-49aa-bf05-c9ecee25bc7e" />

# Turnication

***

<img width="693" height="290" alt="{823C22E8-00C7-47A9-8A4C-CD89FC3FA334}" src="https://github.com/user-attachments/assets/387d82c4-9c28-4f6c-b060-8f614130569c" />

***



