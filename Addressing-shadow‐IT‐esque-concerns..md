# Part 1: Chrome Extension lookups

### Concerns for chrome extensions
A legitimate concern for security professionals is the concept of shadow-IT. More or less, shadow-IT refers to infrastructure or services that are provisioned by people or groups in an organization outside of IT, in order to bypass limitations or restrictions. While browser extensions are not considered 'shadow-IT' by nearly all considerations, they are similar in nature; users will install browser extensions to circumvent restrictions and policy or extend functionality - oftentimes using extensions that interact with their browser session, or reaching out to third party services. As such, they can still pose as a problem in organizations who seek to limit data leakage, ensure secure endpoints, and enforce acceptable use.

Some examples of potentially concerning extensions:

* VPN 
* Tampermonkey
* Shopping/coupons
* Productivity tools
* Password managers (BESIDES corporate)

Many of these extensions require far more permissions than they actually need, and will track user actions as well. For example, users will be tracked by coupon extensions - these users may be served phony ads that relate to their tracked interests across a multitude of websites, introducing the potential for malware, scams, and phishing. Productivity tools that hook into the session for ease of use may collect user information, information on the webpage, and track user activity. Information that is collected by the third party that manages and collects data to monetize their extension may be exposed, releasing sensitive data that would normally be protected otherwise. Most users see these extensions as a benefit to their experience on the job, improving their productivity and quality of work. However, these extensions are most likely not audited, properly assessed for their risk, or approved by appropriate parties. 

So, instead of creating a restrictive whitelist and annoying every user, what does the process look like to properly consider security, while not impeding legitimate work? 

### How to gain visibility

Cyber security professionals can use a handful of tools to gather the various extensions in use from their entire user-base; extensions are saved locally on user devices:

* XDR response scripts - built in lives response functionality can gather directory information
* Powershell - will need proper permissions 
* Python scripts - will usually wrap a powershell session, but makes parsing and storing information a bit easier.

The high-level steps in your script should look vaguely like this:
- Determine the user base (EDR host groups/users in a domain)
- Navigate to the extensions directory (usual location for Chrome on Windows: C:\Users\<user>\AppData\Local\Google\Chrome\User Data\Default\Extensions)
- Retrieve the names of the folders (folder names are the unique ID for chrome extensions)
- Export data, continued and integrated use should utilize a database of sorts

### How to automatically gather information about extensions

While you _can_ gather information from the google web store automatically, it is technically against their terms of service (and robots: https://chrome.google.com/robots.txt). However, their terms of service implicates this under the 'Don’t abuse our services' section. If you automate the extraction in a time that it would reasonably take for someone to search for an extension, ctrl+C & ctrl+v the description and name, then you are _probably_ in the clear. As I am running and testing my scripts one at a time and not in excess, I am not automating anything. However, I will add a sleep function when I gather information in quick succession. 

### Maintaining a database of extensions








