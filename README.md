DCSync Attack & Detection

DCSync is an attack where a threat actor impersonates a Domain Controller to trigger AD replication and extract password hashes without ever touching the DC directly.


In this lab I RDP'd into WS01 as bob, then used runas to spawn a command shell as the user Rocky who had been granted replication permissions (Replicating Directory Changes and Replicating Directory Changes All).
<img width="854" height="125" alt="image" src="https://github.com/user-attachments/assets/0e423fb9-3f54-4781-a848-41f28ce10004" />



From that shell I navigated to the Mimikatz directory and ran lsadump::dcsync targeting the Administrator account, which returned the NTLM hash.

<img width="975" height="452" alt="image" src="https://github.com/user-attachments/assets/7c4a0bea-6895-4009-8c16-cdd4edb5d0cc" />


<img width="946" height="442" alt="image" src="https://github.com/user-attachments/assets/830cf415-d2ca-426b-ad87-cb591e8224b5" />


For detection I connected to DC1 as htb-student and filtered Event Viewer for Event ID 4662 — the event generated whenever an AD object is accessed via replication. The key indicator is that the initiating account is a regular user (rocky) rather than a Domain Controller, which is immediately suspicious. The Task Category for these events is Directory Service Access.


<img width="683" height="486" alt="image" src="https://github.com/user-attachments/assets/668dccef-8f4b-4af9-af23-9eaea84e44f4" />
