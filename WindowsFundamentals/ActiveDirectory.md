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

Now that it's been created, we can link/apply the GPO to the Management, Marketing, and Sales departments 
