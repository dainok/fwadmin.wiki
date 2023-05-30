# Utilizing FWAdmin

The Firewall component in FWAdmin is responsible for storing the necessary credentials to terminate traffic sessions when their designated time expires.

* Firewall: this component serves to store the necessary credentials for terminating traffic sessions upon the expiration of their designated time.
* Device group: it facilitates the organization of NetBox devices into logical groups for improved management.
* Dynamic list: this component plays a crucial role in publishing the IP addresses of NetBox devices associated with their respective device groups.
* Session request: users have the ability to submit session requests for approval. Alternatively, they may choose to self-approve such requests.

Upon approval of a session request, while it remains active, the associated dynamic lists disseminate the IP addresses of the connected devices. Once all session requests for a specific dynamic list have expired, the content is cleared, and a batch process is initiated to terminate active sessions on the firewalls.

## NetBox basic components

Before utilizing FWAdmin, it is essential to have NetBox as the repository for all your infrastructure data. For conducting a FWAdmin test, the following minimum requirements are necessary:

* One site (`Organization` -> `Sites`).
* One manufacturer (`Devices` -> `Manufacturers`).
* One device type (`Devices` -> `Device Types`).
* One device role (`Devices` -> `Device Roles`).
* All devices you need (`Devices` -> `Devices`).
* One interface per each device (`Devices` -> `Devices` -> your device -> `Interfaces`).
* One IP address per interface (`IPAM` -> `IP Addresses`) and bound it to device interfaces.

The aforementioned steps represent the fundamental usage of NetBox. For further details, please refer to the official [documentation](https://docs.netbox.dev/en/stable/installation/ "NetBox Documentation").

## Firewalls

To ensure the proper termination of active connections when sessions expire, it is crucial to add all firewalls with configured EDLs to FWAdmin. Follow the steps below to add a new firewall:

Go to `FWAdmin` -> `Firewalls` and add a new firewall:

* Name: the name of the firewall.
* Address: the FQDN or the IP address.
* Model: the model of the firewall.
* Secret key: the password or the secret key to connect to the firewall.
* Verify cert: uncheck to skip certificate validation.

![Add firewall](files/fwadmin-firewall.png "Add firewall")

By adding the firewalls correctly, FWAdmin will be able to terminate active connections effectively when sessions expire.

## Device groups

NetBox devices can be grouped and associated to multiple EDLs. A classic use case involves ICS components, grouped into production lines, grouped into plants.

Go to `FWAdmin` -> `Device groups` and add a new device group:

* Name: the name of the group.
* Devices: all associated NetBox devices.

![Add device group](/files/fwadmin-devicegroup.png "Add device group")

## Dynamic lists

To create a dynamic list that references multiple device groups and can be selected by users for requesting access, follow these steps in FWAdmin:

Go to `FWAdmin` -> `Dynamic lists` and add a new dynamic list:

* Name: enter the name of the dynamic list. This name should be visible to users and allow them to understand what they are requesting in terms of systems, protocols, or applications.
* Description: enter a detailed description of the dynamic list. Include all the necessary information to help users understand what they can request and the applicable rules.
* Device groups: select the devices that should populate the dynamic list once it is activated. Choose the appropriate device groups that are relevant to the dynamic list.
* Firewalls: specify the firewalls where the dynamic lists will be configured. These firewalls are associated with the dynamic list. When the dynamic list is no longer used (all associated sessions have expired), a scheduled batch process will clear the sessions on those firewalls.
* Rule: enter the name of the rule where the External Dynamic List (EDL) is configured. This rule determines the traffic sessions that will be cleared by the batch process. All traffic sessions allowed by this rule will be terminated.

![Add dynamic list](/files/fwadmin-dynamiclist.png "Add dynamic list")

By following these steps, you can create a dynamic list in FWAdmin that references specific device groups, is associated with designated firewalls, and has a defined rule for clearing traffic sessions.

## Roles

Within the FWAdmin system, there are two distinct roles that provide different capabilities:

* Users: can request sessions by selecting one or more dynamic lists and can self-approve their own session requests.
* Approvers: can configure FWAdmin objects and have the authority to approve user requests.

To configure these roles in the Django administration user interface, the usual process involves associating multiple permissions with a group and then associating the groups with users.

Go to `Admin` (`/admin` url) -> Permissions and create the following permissions:

* `can_add_request_for_session` with `FWAdmin > Session Request` (`view`, `add`).
* `can_approve_request_for_session` with `FWAdmin > Session Request` (`view`, `change`).
* `can_list_edl` with `FWAdmin > Dynamic List` (`view`).
* `can_manage_device_groups` with `FWAdmin > Device group` (`view`, `add`, `change`, `delete`).
* `can_manage_edl` with `FWAdmin > Dynamic List` (`view`, `add`, `change`, `delete`).
* `can_manage_firewall` with `FWAdmin > Firewall` (`view`, `add`, `change`, `delete`).
* `can_read_tag` with `Extras > Tag` (`view`).

Go to `Admin` (`/admin` url) -> Groups and create the following groups:

* `fwadmin_users` with permissions `can_add_request_for_session`, `can_add_request_for_session`, and `can_read_tag`.
* `fwadmin_admins` with permissions `can_approve_request_for_session`, `can_manage_device_groups`, `can_manage_edl`, `can_manage_firewall`, and `can_read_tag`.

Additionally, for the `fwadmin_admins` group, you have the option to include the `can_add_request_for_session` permission. This allows the administrators to have the ability to add session requests as well.

Go to `Admin` (`/admin` url) -> Users and create the necessary user accounts for your organization by providing the required information.

By following the provided example and customizing the permissions based on your organization's needs, you can easily create the appropriate permissions and roles within FWAdmin.

## Session fencing batch

Before utilizing FWAdmin, it is important to ensure that the session fencing batch script is scheduled to run at regular intervals.

Go to `Other` -> `Scripts` -> `SessionFence` and add a new recurrent script:

* Schedule at: set the current date and time.
* Recurs every: `5` (in minutes).
* Commit changes: checked.

![Add script](files/netbox-script.png "Add script")

With the above configuration, the session fencing batch script will run every five minutes, clearing expired sessions on the firewalls by making API calls. This ensures the timely termination of active connections as sessions expire.

## Session requests

Users with `can_add_request_for_session` permissions can create request sessions.

Go to `FWAdmin` -> `Session requests` and add a new session request:

* Dynamic lists: the dynamic lists that should be enabled in the specific timeframe.
* Request reason: the reason of the request.
* Start at: when the session should start.
* End at: when the sessions should end.

![Add session request](files/fwadmin-sessionrequest.png "Add session request")

Once the session request has been added, it can be self-approved by the user itself or approved by who has the `can_approve_request_for_session` permission.

![Self-Approve](files/fwadmin-sessionrequest_selfapprove.png "Self-Approve")

![Approve](files/fwadmin-sessionrequest_approve.png "Approve")
