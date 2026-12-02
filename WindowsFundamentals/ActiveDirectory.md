The main idea behind this section is that users, workstations/servers, and security groups are all files within folders (Organizational Units, or OUs) in the active directory. We can assign these groups security permissions and group policies.

The active directory is stored/synced across Domain Controllers.

<img width="915" height="451" alt="image" src="https://github.com/user-attachments/assets/421b58fc-b28e-402b-808a-37ea2ba035ab" />

We can configure Group Policy Objects (GPOs) with Group Policy Management:
<img width="954" height="577" alt="image" src="https://github.com/user-attachments/assets/e9adaa43-5c86-4396-8a7e-4da60373eaf5" />

Editing a GPO will open the Group Policy Management Editor. Here we can change policy settings and see an explanation on what it does and accepts.
<img width="787" height="565" alt="image" src="https://github.com/user-attachments/assets/f7f12c61-2fe0-425b-a95f-35247fca3e66" />

"GPOs are distributed to the network via a network share called SYSVOL, which is stored in the DC. All users in a domain should typically have access to this share over the network to sync their GPOs periodically. The SYSVOL share points by default to the C:\Windows\SYSVOL\sysvol\ directory on each of the DCs in our network."

"Once a change has been made to any GPOs, it might take up to 2 hours for computers to catch up. If you want to force any particular computer to sync its GPOs immediately, you can always run the following command on the desired computer:"(powershell) 'gpupdate /force'

Here we're tasked with creating a new GPO called Restrict Control Panel Access, and we'll enable "Prohibit access to Control Panel and PC settings"
<img width="919" height="565" alt="image" src="https://github.com/user-attachments/assets/9ecbd576-3075-46c3-8832-bc8e3b6f5c45" />

Now that it's been created, we can link/apply the GPO to the Management, Marketing, and Sales departments:
<img width="923" height="619" alt="image" src="https://github.com/user-attachments/assets/638c1d38-984e-44d6-b82e-8d384673b57c" />

Next, we create a new GPO for Auto Lock Screen, which will be applied to all workstations, servers, and controllers:
<img width="787" height="565" alt="image" src="https://github.com/user-attachments/assets/e8f65431-1bb6-4f08-a422-291732aaa539" />



When using Windows domains, all credentials are stored in the Domain Controllers. Whenever a user tries to authenticate to a service using domain credentials, the service will need to ask the Domain Controller to verify if they are correct.
Two protocols can be used for network authentication in windows domains:

  Kerberos: Used by any recent version of Windows. This is the default protocol in any recent domain.
  NetNTLM: Legacy authentication protocol kept for compatibility purposes.

Kerberos authentication is the default authentication protocol for any recent version of Windows. Users who log into a service using Kerberos will be assigned tickets. Think of tickets as proof of a previous authentication. Users with tickets can present them to a service to demonstrate they have already authenticated into the network before and are therefore enabled to use it.

Key Distribution Center (KDC) - a service usually installed on the Domain Controller in charge of creating Kerberos tickets on the network.
The KDC will create and send back a Ticket Granting Ticket (TGT), which will allow the user to request additional tickets to access specific services. 
<img width="1047" height="416" alt="image" src="https://github.com/user-attachments/assets/953492c9-ff93-440d-aaf2-cc47d6ea2aa0" />

When a user wants to connect to a service on the network like a share, website or database, they will use their TGT to ask the KDC for a Ticket Granting Service (TGS). TGS are tickets that allow connection only to the specific service they were created for. 



Trees - Active Directory supports integrating multiple domains so that you can partition your network into units that can be managed independently. If you have two domains that share the same namespace (thm.local in our example), those domains can be joined into a Tree.
If our thm.local domain was split into two subdomains for UK and US branches, you could build a tree with a root domain of thm.local and two subdomains called uk.thm.local and us.thm.local, each with its AD, computers and users:
<img width="1218" height="963" alt="image" src="https://github.com/user-attachments/assets/64f44012-5760-4d7e-8ee3-5f599a1e03f4" />

Forests - The domains you manage can also be configured in different namespaces. 
<img width="2778" height="1119" alt="image" src="https://github.com/user-attachments/assets/06e61020-7e41-4c33-be56-e83bd79275ca" />

Trust Relationships - domains arranged in trees and forests are joined together by trust relationships.
    - having a trust relationship between domains allows you to authorise a user from domain THM UK to access resources from domain MHT EU


