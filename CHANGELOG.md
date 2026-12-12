# Ardoise release notes

What changed in each version, newest first. Download the latest version at https://download.neolabs.cloud/ardoise

## Ardoise 0.9.79

### Fixed
- **The host always starts on its own.** After a restart from the web client, a host could stop at the boot menu and wait for someone to press Enter, with no countdown. The boot menu is now hidden and Ardoise starts after 3 seconds on every host, whatever its older boot settings say, also after a start that didn't finish. Keys from a KVM or a keyboard left plugged in no longer stop it. Esc (or F4) during the start still shows the menu, with safe mode. The update rebuilds the boot menu, and if it ever lacks these lines the host rebuilds it itself at its next start.
- **Exit maintenance mode starts the VMs again.** The VMs that maintenance mode shut down start again when you exit it. If the host restarted during maintenance mode, the VMs set to start with the host start too, in their startup order, like a normal start. It shows as "Start VMs after maintenance" in Recent tasks. If you exit maintenance mode while VMs are still shutting down, Ardoise stops shutting them down and never powers off a VM it just started.
- **The console shows maintenance mode.** The host's monitor shows MAINTENANCE (Maintenance mode on the other console looks) while the host is in maintenance mode, instead of HEALTHY.
- **A clean screen at a restart.** System messages no longer show on the host's monitor while it shuts down.
- **Cluster updates show every host's time,** also the host you are signed in to (it restarts during the update), and "under 1 min" for a host that needed no restart.

### Changed
- The support file (Export logs, on Monitor and in the host Actions menu) includes the boot menu settings: the settings files, and from the menu only the lines for its timer, marks and entries. No password lines.
- A new release check boots the real boot menu under UEFI and fails the release unless the host starts on its own, also with an older host's settings and with stray keys pressed.


## Ardoise 0.9.78

### New
- **Port group settings (networking phase 3).** Edit a port group opens a short step-by-step window: General, VLAN, Security, Traffic shaping, Failover and Review. The Port groups list has a new Security · Shaping column.
- **VLAN modes.** None (untagged only), One VLAN (1 to 4094), All VLANs (trunk, what ESXi calls VLAN 4095) and Some VLANs (trunk with a list such as 10, 20, 30-39). On a trunk the VM gets the listed VLANs with their tags and everything else is dropped.
- **Security.** Promiscuous mode, MAC address changes and Forged transmits, set per port group, or left as Same as the switch (the default). Enforced on the host for each VM network adapter, and kept as VMs start, stop and move.
- **Traffic shaping.** Average and peak bandwidth (Mb/s) and burst size (MB) for traffic from each VM on the port group.

### Changed
- VMs on a port group with VLAN None now get untagged traffic only. Tagged frames to or from them are dropped. Use All VLANs or Some VLANs for a VM that tags its own traffic.
- Existing switches keep how they worked before: MAC address changes and Forged transmits allowed, Promiscuous off. New switches start with all three off.
- A host network (hn) can't be on a trunk port group.


## Ardoise 0.9.77

### New
- **Recover a host.** When a host's boot device dies (BOSS card, SD card, USB stick or disk), boot the 0.9.77 installer and pick Recover a host. It finds the host on its datastore disks (or on a NAS share you type), shows its name, address, datastores and VMs, and installs Ardoise on the new boot device you pick. Nothing on the datastores is erased: the disks that hold them are not even offered. You type only a new root password. At the first start the host has its name, address, network, firewall, time, schedules and startup order back, reconnects its datastores, registers its VMs and starts them as they were set to.
- **Host settings file.** Each datastore now holds `<host>.host-settings.json` in its ardoise-config folder, next to the locked nightly copies: the host's settings with no passwords, NAS logins, certificate keys or license key. It is rewritten within a minute of a change. Each VM's own settings file beside its disks is unchanged.
- **Finish recovering** (Manage › Configuration backup). What needs a password waits here after a recovery: paste the recovery passphrase once to bring back other users, NAS logins, the certificate and the license from the newest locked copy, or type a NAS login to reconnect that datastore and its VMs. A one-time notice at sign-in says what is waiting. Optional: Hide for now keeps the host running as it is.
- **Boot-media mode.** Installed on a USB stick or SD card, Ardoise keeps no VMs on it (no datastore1), like ESXi, so the card doesn't wear out. The installer says to add a datastore on another disk.
- If the machine's network adapters changed, Recover a host asks which adapter carries the host's address, and other switches keep the adapters that are still there.

### Fixed
- Edit settings › Options: Change order no longer splits over two lines when the startup text is long.


## Ardoise 0.9.76

### Fixed
- **VM summary console.** 0.9.75 squeezed the console picture to fit the page, with dark bars around it. The Console tile now stands on the left over two rows and the picture keeps the screen's own shape, about twice as big, with no bars at any resolution. Notes sit in the same tile under the buttons; Guest and Protection are on the right, Hardware in two columns under them. The page still fits one screen on a computer.
- In a cluster, the host line above a host's pages is a little shorter, so cluster VM pages fit too.


## Ardoise 0.9.75

### Fixed
- **One slate: every page fits the screen on a computer.** Pages opened from the Navigator no longer scroll on a desktop browser window, like a hypervisor dashboard: you arrive and everything is in view. iPad and iPhone still scroll, with the same clean layout.
- **Host summary** is tighter: the meters carry the big number on their title line, Services fit one line each, and Hardware and configuration opens from the link in the header card instead of taking a row of its own.
- **VM summary**: a shorter console picture, and Hardware in two columns beside Notes.
- **Monitor › Notifications**: the alert groups sit in one tile, the groups on the left with how many alerts are on, the selected group's alerts on the right. Delivery rules is the last entry.
- **Cluster › Settings** in three columns. **Cluster › HA**: shorter status and how it works; the Heartbeat table shows how many of each host's VMs are protected, and the Restart priority list scrolls inside its tile when there are many VMs.
- **A host's summary in a cluster** drops the cluster button from its header card: the path line above it already leads there.
- **Cluster › Overview** shows the four most recent moves and up to four shared datastores (with a link to the rest).
- Charts are a little flatter on a computer, so VM Monitor fits.
- The layout check that runs before every release now fails any desktop page that scrolls (1600 x 900 and 1900 x 960 windows), so a page can't slip back.


## Ardoise 0.9.74

### Fixed
- **Every page opens with the Craie header card.** Virtual Machines, Templates, Migration, Tenants (and each tenant), Backups, Cloud Protect, Recovery, Host › Manage and Monitor, Settings, Storage › Adapters, Devices and Cloud Storage, the Datastore browser, Tenant Networks and each LAN, and the cluster's Overview, Updates, HA and Settings now have the same card as Host, Storage and Networking: an icon, the title, a short line of facts and the page's buttons on the right. On iPhone the buttons sit under the title and wrap instead of spilling out.
- The layout check that runs before every release now fails any page without the header card, so a page can't ship without it again.


## Ardoise 0.9.73

### New
- **Teaming and failover for each virtual switch.** Edit teaming opens one window: load balancing (Failover only, By VM, or By IP hash with an LACP group on the physical switch), the failover order as three lanes you drag adapters between (Active, Standby, Unused; arrows on iPad and iPhone), how a failure is detected (link status, or beacon probing of the gateway on the management switch) and Failback. Hosts that never change it keep working exactly as before (Failover only, in uplink order).
- **A port group's own order.** In a port group's settings, Own failover order picks the adapter it prefers, with the others standing by, while the rest of the switch keeps the switch order. Classic use: Glide or Storage on nic1, everything else on nic0. Works with By VM and By IP hash and needs a VLAN on the port group.
- **Check after saving.** After a teaming change the switch page checks the team: every adapter has a link, all at the same speed, which adapter carries traffic, and for By IP hash whether the physical switch answers LACP on every adapter, with Use By VM as a one-click fix when it doesn't. Changing the management switch's team is undone by itself unless you keep it, like other network changes.
- **The switch page** shows the team setting, which port groups follow the switch or keep their own order, what each adapter carries now, and Protected when one adapter can fail with nothing going down.


## Ardoise 0.9.72

### New
- **Networking in the new Craie look.** A header card with what the host has and buttons to add a port group, a host network or a virtual switch; tabs for Port groups, Virtual switches, Host networks, Physical adapters, TCP/IP, Firewall and Tailscale. An adapter without a link shows at the top with what it means and Check again. The Port groups tab shows the adapters, the traffic now and the host networks, then one row per port group with its VLAN, its switch and what uses it.
- **A page for each virtual switch,** with a drawing of it: port groups and host networks on the left, the switch, then its uplinks with their speed (amber when a link is down). Then its settings, port groups and uplinks.
- **Host networks.** The host can now have more IP addresses than its management one (hn0): one per port group, each carrying what you choose: Management, Ardoise Glide, Storage, Backups or HA heartbeat. A host network never gets a default gateway, so management stays as it is. The Host networks tab shows which network carries what.
- **Add host network wizard:** port group (an existing one or a new one with its VLAN, and jumbo frames if you want them), IP settings, services, ready to complete. In a cluster it adds the network on every host at once with the next free addresses, then the hosts ping each other with full-size packets; if one can't reach the others, the network is taken off every host again. A host network missing on one host can be added from the tab with one button.
- **Ardoise Glide uses its network.** When two hosts both have a Glide network in the same subnet, VM moves send memory and disks over it instead of the management network.
- **HA heartbeat on a second network.** When a host stops answering on its management network but still answers on its HA heartbeat network, Ardoise HA does not restart its VMs elsewhere: the host is alive and its VMs keep running.
- **Test a network** (single host): check that a host network reaches a NAS or another host with full-size packets.


## Ardoise 0.9.71

### New
- **The Navigator, like the ESXi Host Client.** One tree on the left: Host (Manage, Monitor), Virtual Machines with a power dot for each VM (each opens to its Monitor, Snapshots and Backups), Storage with each datastore (amber when one is down), Networking, Backups and Tenants, with counts. Branches stay open the way you left them, and « folds it to a column of icons. On iPad it shows the icons; on iPhone it opens from the menu with large rows.
- **Storage in the new Craie look.** One row per datastore with its type, where it lives, its status and how full it is, plus labels such as Every host, ISO library and Backups only. A datastore that is down shows at the top with Try again. Then the ISO library and, in a cluster, which datastores every host mounts, with Add on that host or Try again when one is missing.
- **Each datastore has its own page.** Click a datastore in the Navigator or the list: what it is, how full, the space promised to VMs, its read and write speed, which VMs live there, and in a cluster each host's mount with a fix button. Files is the Datastore browser; Monitor shows the last hour.
- **Add datastore: Test the share, and every host at once.** The NFS step has Test the share, which checks that this host can read and write the share before anything is added. In a cluster, Add on every host is on by default: each host is tested, then the share is added on all of them, or on none.

### Fixed
- Navigator buttons are large enough to tap on an iPad in landscape.


## Ardoise 0.9.70

### New
- **The VM page in the new Craie look.** A header card with the VM's state, its system, where it runs and how long it has been up, with Console, Power, Restart, Edit settings and Actions. Below it: CPU, memory and storage meters; the console, the guest (system, host name, IP addresses with a copy button, guest tools, drivers) and a new Protection tile (Ardoise HA, Restart if it crashes, last backup, snapshots); then the hardware and your notes. Works the same on desktop, iPad and iPhone: on iPad the third tile spans the width, on iPhone every tile stacks and Restart and Edit settings move into Actions.
- **The Host summary in Craie.** A header card with the host's state, license and buttons (Create VM, Maintenance mode, Reboot, Shut down). Then CPU, memory and storage meters; virtual machines, datastores and networking; health, services and the Troubleshoot fixes, one click away. The long hardware and configuration list folds away so the page stays short.
- **Restart if it crashes.** Turn it on in Edit settings › Options. If the VM crashes, Ardoise powers it back on by itself, up to 3 times an hour so a VM that crashes as it starts never loops. Not while the host is in maintenance mode.
- **HA restart priority and the owner in Edit settings.** Set a VM's Ardoise HA priority (High, Medium, Low, Off) and its owner (your own, or a tenant) right in Edit settings › Options.

### Fixed
- **Maintenance mode no longer fails because of a VM that shut down.** A VM that was shut down (or shut itself down) while it was being moved counts as stopped, which is all maintenance mode needs.
- **Growing a disk says what to do next.** For Windows: Disk Management, right-click the drive, Extend Volume.


## Ardoise 0.9.69

### New
- **Troubleshoot: fix it with a button.** Each VM has Actions › Troubleshoot with Cancel stuck move, Force power off and Wake from sleep, and each host has Manage › Troubleshoot with Restart management service, Clear stuck tasks and Reconnect datastores. Every fix says what it does and whether it is safe before it runs, the fix that matches what is happening is marked Suggested, and "Show command" shows what Ardoise does underneath for those who want to learn it. Nobody has to type a command. These fixes work even without a license key.
- **A move that stops making progress says so on the VM page.** After 5 minutes with no progress, the VM page offers Cancel move, Keep waiting or More fixes.
- **Create VM is a wizard, in the new Craie design.** Five steps on a rail (Name and guest OS, Hardware, Storage and network, Install and options, Ready to complete) with a live summary. The guest OS is a tile, vCPUs, memory and disk have − and + buttons and a slider with what the host has free, and datastores, networks, owners and ISO files are rich pickers with icons, free space and badges. Drivers are a clear choice: Compatible (recommended for installing Windows: Setup finds the disk on its own) or Fast (VirtIO).
- **Edit settings in Craie.** Hardware, Disks, Network cards, CD/DVD drives, Options and Advanced on a rail, with Live, Cold and New tags on each item, Add tiles, and one Drivers switch that sets every disk and network card at once. Save lights up only when something changed, and closing with unsaved changes asks first.
- **Snapshots are flagged before a move.** A VM with snapshots can't move between hosts (they stay with the host they were taken on). The move window, maintenance mode and cluster updates now say so up front and name the VMs, instead of failing part way.

### Fixed
- **VMs no longer go to sleep.** A Windows VM could put itself to sleep and show a black screen that only a command could wake. Sleep is now turned off for every VM, and a VM that is already asleep shows Wake on its page.
- **Storage page "pool not found".** A temporary folder datastore that a backup opens and closes could break the Storage page and the VM list while it vanished. Ardoise now skips those.
- **Power off works in any state,** including a VM that is moving or stuck. Power off also stops a stuck move first.
- **Cancel move works after the management service restarted,** and a move that makes no progress for 10 minutes now stops by itself. The VM keeps running where it was.
- **HA no longer mistakes a busy host for a dead one.** A long move could delay the run leases HA uses, so HA declared a working host down. Leases now keep renewing whatever the host is busy with.
- **The VM list stays live during a move.** Moves now run on their own connection to the hypervisor, so pages, leases and the VM list never wait behind one.
- **Quiesced snapshots have a time limit.** If the guest tools don't answer within 30 seconds, the snapshot is taken without quiescing instead of hanging, and the guest is always thawed.
- **A VM paused because its storage stopped answering or filled up says so,** with what to do.
- **Restart management service** is now a button in Manage › Services and Troubleshoot. Running VMs keep running.
- **HA page:** when every VM is protected, it says so instead of "0 VMs not protected".
- Add a virtual switch explains when you need one.

### Security
- **io_uring is turned off on every host,** and **Bluetooth is turned off** (a server has no use for it). Both are common ways in for kernel attacks.

### Notes
- Windows Setup with Fast (VirtIO) drivers still needs Load driver from the guest tools disc. Compatible is the default for Windows for that reason; switch to Fast in Edit settings › Hardware › Drivers after installing the guest tools.


## Ardoise 0.9.68

### New
- **A new Ardoise HA page.** HA is now turned on from a large tile at the top of the page, with a short explanation of how it works and which VMs it would protect. Turning it on first shows what to expect: the VMs that will be protected, the ones on a local disk that won't, the heartbeat and the spare room. When HA is on, the page shows it protecting your VMs with live heartbeats for each host, and Turn off sits at the bottom.
- **Tree lines in the Datastore browser.** The folder tree on the left draws lines from each datastore and folder to what is inside, and any datastore or folder opens in place at any depth. The folder you are in stays highlighted with its parents open.

### Fixed
- **Install guest tools uses the right CD/DVD drive.** When the guest tools disc is already in a drive (Windows setup puts it there), Ardoise now says which drive instead of putting a second copy in the first drive over the Windows disc. Otherwise it uses an empty drive.
- **Provisioned space shows the real numbers.** The Storage page counted only disk files at a datastore's top, so datastores holding VM folders showed 0 B. It now counts the disks VMs use, and on shared datastores the disks of VMs on every host of the cluster.
- **Running for after a live move.** A VM moved live to another host keeps counting from when it really started, instead of from when it landed on the new host.
- **Switching hosts in the Datastore browser.** On a host that doesn't have the datastore you had open, Ardoise now opens that host's own datastore instead of a "not found" error.

## Ardoise 0.9.67

### New
- **Leftovers on datastores, shown and cleaned up.** At a datastore's top, the Datastore browser now tags each folder "In use by" the VM that uses it, or "Not used" with the reason, and shows each folder's size. When folders are left over, a banner says how many and how much space, and Review leftovers lists them across the whole cluster so you can remove them after a look. VM folders in use, backups and ISO files are never listed. If a host can't be reached, nothing is marked as not used.

### Fixed
- **Moves leave no copy behind.** Moving a VM to another datastore now also removes its old folder once it holds no disks, as ESXi does.

## Ardoise 0.9.66

### Fixed
- **Moving VMs onto a NAS share that squashes root (found the cause).** Ardoise's management service sees datastores read-only for safety, and all its datastore writes go through a small root file service. The NAS checks added in 0.9.62 to 0.9.65 wrote their test files from the management service itself, so they could never learn which user the NAS gives new files, and the disk file kept being created with an owner the NAS refuses. The checks and the direct file creation now go through the file service, so new disk files on such a share get the share's own owner and moves onto it work.

## Ardoise 0.9.65

### Fixed
- **Moving VMs onto a NAS share that squashes root.** 0.9.64's fix did not take effect in the field: moving a VM's disk onto such a share still stopped with "Operation not permitted". When the share refuses the hypervisor's file creation, Ardoise now makes the disk file directly on the share, then carries on with the move. The same applies to new VMs and added disks on such a share. Ardoise also notes in its log which owner it used, to make any further NAS issue quick to diagnose.

## Ardoise 0.9.64

### Fixed
- **VM disks on NAS shares that squash root.** A NAS share set to squash root (All Squash, as on UniFi Drive) runs VMs fine, but Ardoise could not make new disk files there, so moving a VM's disk onto it failed with "Operation not permitted". Ardoise now makes disk files on such shares owned by the share's own user, so new VMs, added disks and moves onto the NAS work. No change on the NAS needed.
- **The "Not VM disks" label is gone** for these shares. Ardoise now checks a share by writing and reading a test file, and only warns when this host can't write to it at all.
- **One snapshot change at a time.** While a snapshot is being taken, reverted or deleted, the Snapshots tab says so and its buttons wait. A second click gets a plain answer instead of a technical error.
- **Recent tasks shows the whole message.** A long result now wraps instead of being cut off at the window's edge.

## Ardoise 0.9.63

### Fixed
- **Console Upload into Windows VMs.** The copy through the guest tools now goes in small pieces. Before, the Windows guest tools stalled on the first piece, so the upload failed after a minute and left an empty file on the desktop.
- **The upload panel shows the copy into the VM.** The bar's first half is the trip to the host, the second half the copy into the VM ("Copying into the VM: 40 MB of 155 MB"). Cancel is greyed out while the VM copy runs.
- **A failed copy cleans up after itself.** The partial file is removed from the VM, and the message says what went wrong instead of "no guest tools".

## Ardoise 0.9.62

### New
- **Upload from the console.** A new Upload button in the VM console, next to Paste text. Drop a file or choose one (up to 2 GB). With the guest tools running it lands on the Public Desktop (C:\Users\Public\Desktop) on Windows or in /tmp on Linux. Without the guest tools (or during Windows setup) Ardoise puts it on a small disc named ARDOISE-UPLOAD in the VM's CD/DVD drive, with Eject disc. Admins only; each upload shows in Recent tasks.

### Changed
- **No scrolling inside tiles.** Every tile now shows all its content on every desktop window. Only long lists (tables, VM lists, file lists) scroll in their card; when a page holds more than fits, the page scrolls as a whole. The release checks now fail any tile that scrolls inside, down to 650 px tall windows.
- **NFS datastores that can't hold VM disks are named.** When a NAS maps root to another user (root squash or all squash), Ardoise now says so when you add the datastore and on its details ("Backups, templates and ISOs. Not VM disks"). Move VM no longer offers it as a disk destination, and a move to one stops with a plain message instead of "Operation not permitted".
- **Windows 11 shows as Windows 11.** Windows 11 reports itself as Windows 10 to the guest tools; Ardoise now reads the build number and names it correctly.
- The Storage list's location column wraps, so the Used column is never cut off on smaller windows.
- On phones the console's Full screen button is hidden (iPhone browsers can't use it), so the toolbar stays on one row.

## Ardoise 0.9.61

### New
- **Ardoise HA.** A new HA tab under Cluster. Turn it on, and when a host fails, its VMs on shared datastores start again on the hosts that are left. Off until you turn it on.
- **Two signals before a restart.** A VM starts elsewhere only when every host that still answers has lost the failed host's heartbeat, and the VM's lease on the shared datastore is more than 3 minutes old. A network blip never starts a second copy.
- **Restart priority.** Set each VM to High, Medium, Low or Off. High VMs start first, each on the host with the most free memory. VMs on a host's own disks can't restart elsewhere and are marked Local disk.
- **Cut off hosts stop their VMs.** A host that loses every other host and its shared datastore stops its protected VMs before the others start them. If a VM won't stop, the host restarts itself, as a watchdog would. You can choose to leave them running instead.
- **Heartbeat.** Each host shows a heart: green when it answers, orange when a beat is late, a red outline when it is down. Also on the cluster Overview.
- **After a failover** the HA tab shows what happened and where each VM went, with Move VMs back once the host is back. A returning host never starts a VM that now runs elsewhere, and removes its old copy (disks kept).
- **Alerts:** VMs restarted by Ardoise HA, a VM that could not restart, and a cut off host that stopped its VMs.

## Ardoise 0.9.60

### Changed
- **Change tenants on your NeoLabs account.** On the Tenants page (when every tenant is in use) and in Host › Licensing, the tenant links now open your NeoLabs account in a new tab, where you add or remove tenants yourself. The new key reaches every host within 15 minutes.
- **Faster tenant changes.** Hosts whose license includes Tenant hosting now check in with NeoLabs licensing every 15 minutes instead of once a day (spread out, and slower after failures).
- **Help for this page** now opens the matching Help Center page on Cluster, Hardware, Security, Users and Configuration backup.

## Ardoise 0.9.59

### Changed
- **Backups keep the number set in the job.** Backups made by a job that was deleted ("Old job") now count toward the Keep of the job that backs up the VM to the same datastore, so they are removed oldest first instead of piling up. Back up now backups are never removed by themselves. Their rows read "Old job · counts toward <job>".
- **Update the agent from the migration card.** When a newer agent is ready, the card offers Update the agent. The agent on the server (Windows or Linux) fetches it from Ardoise, checks it, and restarts on it within about a minute; copies carry on where they were. Never during cut over. Agents from 0.9.59 on can do this; older ones are installed again once.
- **Add to a job from Backups.** "VM has no scheduled backup" now has Add to a job, to put the VM in a backup job in one step (or start a new job with it ticked).

## Ardoise 0.9.58

### Changed
- **The Linux guest tools disc ejects by itself a minute after the tools answer** (it waited 10 minutes of the tools answering without a break). The Windows tools disc keeps the longer wait, since Windows installs drivers and can restart during setup.
- The VM page shows "ejects by itself in N min" next to a guest tools disc while Ardoise is about to eject it.
- Recent tasks and the task list show the datastore's own name (DATASTORE-01, not datastore1).

## Ardoise 0.9.57

Cloud Migration polish from the Windows and Ubuntu test migrations.

### Changed
- **A migrated VM gets the memory the server has installed** (a 2 GB server gets 2 GB). It used to get what the guest reports as usable, about 1.6 GB on Linux. Memory always shows as a clean number.
- **The agent turns itself off in the migrated copy.** A VM made from a migrated server has a new hardware id, so the agent knows it is a copy and never starts there. The original server keeps its pairing.
- **Old file versions in the bucket are removed** when a migration finishes or is removed. Buckets that keep old versions (Backblaze B2 does by default) no longer bill for hidden copies until a lifecycle rule clears them.
- **The wizard suggests a free VM name** (SRV-01-2 when SRV-01 already exists).
- **Cut over waits until the old server is really off** before it starts the VM by itself, and the card says so when the server is still on 5 minutes after the final copy.
- Migration card: Setup is ticked as soon as the copy is set up; time left reads "about 5 min" (no more "left" twice); the left column wraps instead of cutting off; a finished migration shows the VM it runs as instead of "Last sync".
- Disks read plainly: "/, /boot" or "C:, D:" (was "/boot /").
- The VM page shows the datastore's own name (DATASTORE-01, not datastore1).

### Fixed
- Reset or Restart from Ardoise is shown as done by Ardoise, not "restarted inside Linux".
- The power toast reads "restarting" or "resetting" (was "reset sent").
- The VM page looks again every 10 seconds until the guest tools answer after a start or restart (it showed "Installed, not running").
- The uninstall script prints its last line when pasted line by line.

New agents come with this release: run the install command again on the server to update the agent.

## Ardoise 0.9.56

Cloud Migration you can follow from Ardoise alone, and an agent that comes off in seconds.

### Changed
- **One bar for the whole migration:** each migration card shows one percentage from 0 to 100% (setup to 5%, first copy to 75%, VM disk to 80%, in sync holds at 80% until you cut over, final sync to 95%, starting here to 100%), the steps with checkmarks, when it started, time left, data stored here and speed, and one line that says what happens next. 100% means every step finished.
- **A sync shows on the card while it runs**, with its progress, instead of only in the agent window. Cut over during a sync starts right after it.
- **Faster through Cloud Storage:** Ardoise reads 16 pieces from the bucket at once and looks again right away while pieces are waiting, so it keeps up with a fast upload.
- **Cut over finishes by itself:** when the server shuts itself down for the cut over, the VM starts here about a minute later with nothing to click. Start here now is there to go sooner, and a server that checked in lately is a warning you can confirm, not a refusal.
- **Building the VM disk at cut over is faster** (16 reads at once, written out of order) and its progress shows on the card.
- **Remove migration** clears the card at once; the bucket folder and copies are removed in the background.
- **The agent log** of a migration starts at its own pairing, without lines from earlier migrations on the same server.

### Fixed
- Uninstalling or updating the agent takes seconds: Ardoise gets 15 seconds to hear it, stopping the agent ends an upload in flight, and a leftover shadow copy is removed. Before, an uninstall after the migration was removed waited for ever.
- An agent whose migration was removed in Ardoise stops and says so once, instead of logging "The bucket can't be reached (404)" every few seconds.

### New
- **Uninstall script** for the Windows agent (Uninstall-NeoLabsAgent.ps1): removes the agent in under a minute, whatever state it is in.

New agents come with this release: run the install command again on the server to update the agent.

## Ardoise 0.9.55

Cloud Migration agent: steady upload and clean updates.

### Changed
- **Steadier copy through Cloud Storage:** the agent reports its progress to Ardoise on the side, so reading the disk never stops while it waits for an answer. Before, the upload ran in short bursts with about 10 seconds idle in between.
- **Agent window:** the NeoLabs mark and name sit in the middle of the left band.

### Fixed
- Installing a newer Windows agent over an older one no longer fails (msiexec 1603, error 2753) and no longer leaves the server without an agent.

New agents come with this release: run the install command again on the server to update the agent.

## Ardoise 0.9.54

Cloud Migration that keeps going and goes faster, from the first test outside the network.

### Changed
- **Faster through Cloud Storage:** empty space on a disk is sent as one short message instead of one per 4 MB, the agent sends 8 pieces at once through the bucket (4 before), Ardoise reads 12 at once, and the agent no longer waits up to 30 seconds for new upload links.
- **Clear reason when cloud storage refuses:** when the provider refuses Ardoise (for example a daily download cap reached), the migration card says so instead of saying the server isn't checking in.
- **The agent window never shows the private Cloud Storage link;** it says "through Cloud Storage".
- **Backups, Last night:** a VM counts as backed up when it has a backup today or yesterday, so a run that starts at 10 PM and ends after midnight reads as one night.

### Fixed
- A connection the bucket drops while the Windows agent sends a piece is tried again instead of stopping the whole copy.
- The Migration page keeps refreshing after Try again now and while a failed copy waits for its retry.
- Time left on a migration card comes from recent progress only, so a pause no longer shows hours too many.

New agents come with this release: start a new migration (or install the agent again) to get them.

## Ardoise 0.9.53

A new Backups page: everything on one screen.

### Changed
- **Backups at a glance:** five tiles at the top show last night's backups, the next run, how many VMs are in a backup job, the space backups use and the last 10 days (backed up, warnings, failed, and the last problem).
- **Jobs as tiles:** each scheduled job is a tile with its schedule, its next run, how its last run went and its Actions menu. With many jobs, the tiles scroll in their own row and the page still fits the window.
- **One card, two tabs:** Backups by VM and From other hosts share one card. Open all and Close all work on the open tab, and the tab you used last is kept.
- VMs backed up by their tenant's schedule count as protected.
- **Agent log:** pressing Start copying on a migration adds a line with who pressed it.

### Fixed
- The Scheduled jobs list no longer gets cut off when the page fills up.

## Ardoise 0.9.52

Cloud Migration: migrate a server from another site or another cloud through your own Cloud Storage bucket.

### New
- **Copy through Cloud Storage:** when you install the agent for a migration, choose Copy through: Directly to this host, or Cloud Storage with one of your buckets. Through Cloud Storage the server never reaches this host: it pairs, takes its commands and sends its copies through the bucket, and this host takes them from there.
- **Nothing to set up on the server:** the one install command downloads the agent from your bucket and pairs it. The server only gets links to its own migration's folder, never the bucket's key, so it can't see anything else in the bucket.
- **Both legs on the card:** while copying, the card shows the server into the bucket and the bucket into this host. Pieces are taken out of the bucket as soon as they arrive, so the bucket only holds what is on its way.
- **Cleans up by itself:** when the VM runs here, or the migration is removed, its folder in the bucket is emptied.
- Everything else works as it does directly: Pause, Resume, Copy now, Copy speed, Agent log, cut over and the automatic shutdown.

### Notes
- A server migrated through Cloud Storage needs the 0.9.52 agent. Agents already installed are not changed.

## Ardoise 0.9.51

A cleaner Storage page, faster VM creation after a migration, and clearer cut over.

### New
- **Storage:** the selected datastore's details sit in one wide tile beside the ISO library: usage, disk or location, status, thin disks, device, format, what it is used for and what lives on it, all at a glance.
- **Cut over:** the button reads Start cut over when Now is chosen, and Schedule cut over for a later time.
- **Progress when the migrated VM is made:** the "Migrate with NeoLabs Ardoise Agent" task shows a percentage.
- **Faster VM creation after a migration:** the VM's disk is made straight from the last copy instead of being written out first, so it is written once instead of twice.

### Fixed
- **VMs list Used space with snapshots:** a VM with a snapshot showed only its newest layer. Used space now counts the whole disk with its snapshots.
- **After the final copy:** the card says "Final copy stored · the server is off" once the server shuts down, instead of a warning that it is not seen.
- **In progress tile:** counts every migration that is copying, saving, paused, failed or starting, so it no longer shows a number with "Nothing in progress".

## Ardoise 0.9.50

Migrations are run entirely from Ardoise, copy faster, and finish cleanly. The Storage page shows every datastore at a glance.

### New
- **Everything from the Migration page:** Copy now, Try again now after a failed copy, Pause and Resume copying, Copy speed and Cut over are all on the card or its ⋯ menu. The agent picks each one up within a minute, even while it waits after a failed copy. Nobody needs to go to the server after installing the agent.
- **Agent log in Ardoise:** the agent sends its log every minute. Open it from the card (Agent log) to see what the agent did and why a copy stopped, with what people did in Ardoise, a Problems filter and Download.
- **Install step:** one command installs the agent and pairs it (from an RMM, PowerShell or a remote session); the installer stays as a second choice. The wizard moves on to the disks by itself once the server pairs.
- **The agent window on the server is read only:** status, progress and errors, with no buttons to press. Copy now is gone from the window and the tray menu.
- **Saving the copy:** after the last piece arrives, the card shows the VM disk being built, with progress, instead of a copy that looks stuck.
- **Storage:** the datastore list shows every datastore without scrolling (up to 8 at a glance); the details tile is more compact so the tiles below fit.

### Fixed
- **First copies failed at 100% with "Ardoise can't be reached (The operation has timed out)":** Ardoise built the whole VM disk before answering the agent, which waited only 2 minutes. It now answers at once and builds the disk in the background.
- **Copies were slower than the network:** the agent sent one 4 MB piece at a time and waited for Ardoise to store it. It now sends 4 at once while it reads the next ones, and Ardoise stores each piece as the agent compressed it instead of compressing it again.
- **Copy now after a failure did nothing for 10 minutes:** the agent now asks Ardoise every minute while it waits.
- **Time left:** the agent shows the same time left as Ardoise (it counted the empty part of the disk before). A stale "Next copy" time is no longer shown.
- **In sync:** the card said changes are sent every 15 minutes; they are sent every hour.

## Ardoise 0.9.49

Migrations at full speed, a clearer Migration page, and pairing that works from the setup window.

### New
- **Copy speed:** a migration copies at full speed. At Start copying you can limit it instead (Mbps, in work hours or at all hours), and change it any time with Speed. The agent reads at normal priority during a migration. Cloud Protect copies keep their work-hours limit.
- **Migration page:** one card per migration, on every host of a cluster: the steps (Paired, First copy, In sync, Cut over, Done), progress with the speed and time left, and Speed, Cut over, Show code or New code right on the card. The ⋯ menu has Copy speed and Remove migration. The tiles show what is in progress.
- **Progress during the final sync:** the agent reports how far it read, so the final sync shows a percentage too.
- **Cut over can shut the server down:** after the final sync, the agent shuts the server down (on by default), so nothing changes there after the last copy. Ardoise says when a server stops checking in.
- **New code:** a migration whose code expired gets a new one without starting over.

### Fixed
- **Pairing from the setup window:** saving failed with "The security identifier is not allowed to be the owner of this object".
- **No 10 minute wait after pairing:** a migration no longer tries to copy before its disks are chosen, and a "not yet" answer is asked again after a minute. The silent install now says "Continue in Ardoise".

## Ardoise 0.9.48

Agents pair on servers with no roles.

### Fixed
- **Pairing refused with "Ardoise answered 422":** on a Windows server with no roles (not a domain controller, file server, SQL or web server), the agent sent its empty list of roles in a form Ardoise refused. The agent now sends it correctly, and Ardoise accepts both forms, so agents already installed pair too.
- **The agent shows why Ardoise refused:** when Ardoise answers with plain text, the agent shows that text instead of only a number.

## Ardoise 0.9.47

Agents pair in seconds on busy servers.

### Fixed
- **Pairing no longer runs out of time:** some Windows servers took minutes to answer the questions the agent and the Converter ask about them (41 seconds for the roles alone on one server). Both now read the network cards, disks, roles and shared folders a faster way, in seconds.
- **Console window:** the space around the VM screen is dark like the rest of the window, no longer grey.

## Ardoise 0.9.46

A new console window and VM page, and agents that pair without hanging.

### New
- **Console window:** Ctrl+Alt+Del is one button at the top right. Beside it: Snapshot, Paste text, Send keys (Windows and Linux keys, now with Win+L, Ctrl+Shift+Esc and Ctrl+Alt+Backspace) and Keyboard, the full on-screen keyboard with F1 to F12 and Delete for Mac users. The screen size shows at the bottom.
- **VM page:** the console sits at a fixed place and size on the left and always shows the whole screen, never cropped or scrolled. CPU, memory, disk and network for the last hour sit above four tiles of the same size: Guest OS, General, Hardware and Notes. Open console, Snapshot, Back up now and Move are under the console. On a desktop the page fits the window.
- **Show code on a migration waiting to pair:** opens the pairing step again with the code, Copy, the agent downloads and the silent install command, for as long as the code works.

### Fixed
- **The agent no longer hangs on Pairing:** describing the server could freeze when Windows PowerShell wrote progress messages. The agent now reads them, gives up after 3 minutes with a clear message, and hides an old error while it tries again.

## Ardoise 0.9.45

Cloud Storage, a recovery passphrase you confirm you saved, and agents that pair out of the box.

### New
- **Storage › Cloud Storage:** add a bucket you own at Amazon S3, Backblaze B2, Wasabi or any S3-compatible storage. Pick the provider and region, give the bucket and its keys; Ardoise writes, reads and deletes a test file before it saves. Each bucket shows what this host keeps there, what it is used for and whether it connects (checked every day). Your provider bills you directly; the keys stay encrypted on this host.
- **Configuration backup in the cloud:** tick Configuration backup on a bucket and each nightly copy is also sent there, encrypted with the recovery passphrase. The datastore copy still comes first.
- **Recovery passphrase:** a step in first-time setup, and a warning on every page for administrators until it is saved. You confirm it by typing its last group back. Changing it asks you to save the new one.

### Fixed
- **Agents can pair with an updated host:** every update since 0.9.9 rewrote the host firewall without the agent and converter port (8445), so agents on the same network were refused. The port is now always open; it only answers agents with a pairing code or key.
- **The agent says why it can't pair:** a closed port, a failed secure connection or an unknown name, instead of always "different networks".

## Ardoise 0.9.44

Know which server is migrating to which Ardoise, when several hosts migrate on one network.

### New
- **Paired servers** on the Migration page: every server with the NeoLabs Ardoise Agent, its IP address, Windows or Linux, its migration ID, who started it, its status and when it was last seen. In a cluster it lists every host's servers with an Ardoise host column; search by server or migration ID and filter by host. Click a server on another host to open its migration there.
- **Migration ID** (like MIG-4F2A9C) on each migration, the same in Ardoise and on the server.
- **The agent shows where it belongs:** its window shows the Ardoise host and address it is paired with, the migration ID, who started it and this server's name. Hovering over the tray icon shows the host and migration ID.
- **A code from a second Ardoise:** the agent says which host the server is already migrating to and keeps it, unless you choose Pair here instead (that migration then shows Agent removed). On Linux: neolabs-agent pair --replace.

### Improved
- **Updates page:** the release notes take the room left on the page; Get updates and Roll back keep their own height.
- **Agent tray menu:** Quit replaces Hide this icon. It closes the icon only; copying keeps running and the icon comes back at the next sign-in.
- **After installing or updating the agent,** setup opens only while the server is not paired.
- A migration whose agent was uninstalled or paired elsewhere shows Agent removed.

## Ardoise 0.9.43

A fix release for two problems found testing 0.9.42.

### Fixed
- The NeoLabs Ardoise Agent for Windows installs without error 2753 and uninstalls without error 2762. Its pairing steps now run inside the install, where Windows expects them.
- An agent installed from 0.9.42 that will not uninstall: download the agent again from this host and run it. It replaces the old one, and after that it uninstalls normally.
- Storage and Backups no longer scroll a little on desktop. Each list scrolls inside its own card, also when backups from other hosts are shown.
- Updating or removing the agent closes its tray icon first, so Windows does not ask to close programs or restart. Updating an agent that is already paired no longer opens the setup window again.

## Ardoise 0.9.42

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### New
- **Every desktop page fits the window.** On a computer the page itself never scrolls any more: the window is the page, and long lists scroll inside their own card. Phones and tablets still scroll the page.
- **Tenants dashboard.** Each tenant is a card with its vCPU, memory and storage bars (amber at 80% or more), its VMs, users and last backup. Up to four tenants get big cards with Create VM and Move a VM here; more tenants get compact cards in two columns with a Search box. The four tiles on top show tenants, vCPUs and memory in use, and last night's backups (a failed one in red).
- **NeoLabs Ardoise Agent.** The agent has its new name everywhere (installer, service, tray, Apps and features, Linux package description) and a new setup window: the logo centered at the top, the three steps listed, one box for the pairing code. Paste the code alone or the whole line Ardoise copies (code and address); the address stays hidden behind Change address. The Windows installer downloaded from Ardoise is named after this Ardoise, so the agent comes set to it. When the server can't reach Ardoise, the agent says so in about 20 seconds and what to check, instead of waiting minutes.

### Improved
- **Virtual Machines:** the two groups are headed HOSTS and TENANTS.
- **Migration fits one screen:** an empty list says Nothing yet with a New migration button, saved sources have a ⋯ menu, and What can be migrated is one short line each (details on hover).
- **Datastore browser:** dates read Nov 3, 2026 · 3:24 PM, folder badges sit on their own small line under the name, long names in the tree end with … instead of wrapping, and the side panel is headed Details. The list shows Name, Type, Size and Modified; which VM uses a file shows in Details.
- **Tenants on iPhone:** each tenant is one short card (VMs, vCPUs, memory and last backup in two lines).
- **Pairing code wording:** "Works once, for the next 4 hours." The Copy button copies the code and this Ardoise's address in one line.

### Fixed
- **Notification tiles on iPad (landscape):** four tiles share two columns, so the switches and channel names are no longer cut off.

## Ardoise 0.9.41

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### Improved
- **Backups on iPhone.** On a VM's Backups tab and on the Backups page, each backup is one line (date, then size, how and job) with a ⋯ menu for Restore, Browse and Delete. The three newest show, with Show all below.
- **The console's event log speaks plainly:** a VM started or stopped, backed up or moved, a network link up or down. System messages stay out.
- **Larger F2 menus** on big screens (1440p and up), so they stay readable.

### Fixed
- **Every host shows the same backup dots.** The 10-day dots now combine every host's runs, so a VM backed up on another host shows green here too.
- **A new job shows Never** as its last run until it really runs.
- **Dates on a VM's Backups tab** match the Backups page.

## Ardoise 0.9.40

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### New
- **Backups across the whole cluster.** Backup and snapshot jobs belong to the cluster. New job, Edit and Back up now list every VM in the cluster, grouped by host, whichever host is open, and each host backs up the VMs it holds. A job keeps working when its VMs move. Existing jobs carry over by themselves (jobs of the same name on several hosts become one).

### Fixed
- **A host stays responsive while it backs up a powered-off VM to a NAS.** The copy used to pile gigabytes of unsent data in memory, and the whole host (its pages and its answers to the other hosts) stalled behind it, so the cluster showed it as not responding. The copy now sends each piece before the next, and every host keeps queued writes small.
- **The window always opens.** Refreshing the page while another host was slow could leave it blank for several seconds. It now draws right away and fills in the tenants as they arrive.
- **A cluster update waits for each VM to finish moving back** before the next host goes into maintenance. It could stop with "another migration job is already running".
- **No "host left out" warning** for a host that already runs the new version.

## Ardoise 0.9.39

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### New
- **Backups tab on every VM page.** Next to Summary, Monitor and Snapshots: the VM's backup job, its last 10 days with the reason for any failure, its last backup with **Back up now**, and all its backups with Restore, Browse and Delete.

### Fixed
- **A host stays Connected while it backs up a powered-off VM.** Copying a large disk could keep the host from answering the other hosts for a few minutes, so the cluster showed it as not responding. Big copies now run apart, and a host always answers.
- **A backup no longer cancels a VM's move between hosts.** When a scheduled backup started while a VM was moving (for example right after a cluster update), the backup failed and stopped the move. A backup now waits for the move to finish and runs on the host where the VM lands. A move also waits for a running backup.
- **The console's event log shows clock times** and leaves out the routine sensor reading every two minutes.

## Ardoise 0.9.38

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### Fixed
- **A VM's page no longer fails while that VM is being backed up.** Opening the page during a backup could show "cannot open the folder … Storage source conflict". The backup and the page now share the VM's folder.
- **Moving a VM into a tenant no longer starts that tenant's backup right away.** A tenant whose nightly backup had nothing to back up treated it as a missed run and caught up as soon as a VM joined. The VM is now backed up at the tenant's next scheduled time.
- **A red or amber day on the Backups page says why.** Hover or tap the dot to see the time and the reason, for example "1:28 AM: the VM was started during the backup".

## Ardoise 0.9.37

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### New
- **Console themes.** The host's own screen comes in four looks, picked under F2 › System Customization › **Console Theme**. The change shows right away.
  - **Modern** (the new default): brand panel on the left, terminal readout on the right.
  - **Retro terminal**: an 80s phosphor screen with the VMs, network, services and a short event log.
  - **Hero**: a large glowing mark next to the host name.
  - **Minimal**: mark, host, address and health, with six tiles across the bottom.
- **Show VM names on the console** (on by default) can be turned off on the same screen, since anyone at the monitor can read it without signing in.
- The themes are light: only the health dot, a cursor, the clock and the live numbers redraw.

## Ardoise 0.9.36

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### New
- **Migrate with the NeoLabs Agent.** New migration › Windows or Linux machine has a third choice next to On this network and Over Tailscale: **Using the NeoLabs Agent**.
  1. Pair the agent: download it for Windows or Linux and enter the code, or copy the silent PowerShell install, which installs and pairs in one step.
  2. Disks and VM: tick the disks to migrate (the system disk always goes; leave large data disks such as file shares in place), then the VM name, datastore and network. Copying starts, and the copy stays in sync about once an hour.
  3. Cut over, now, tonight or at a time you pick: a final sync, you shut the machine down and click **It's off, start here**, and the VM starts on this host with drivers added and the machine's own address.
- **Clear finished** on the Migration page (was Clear history) also clears finished agent migrations and their copies.

### Changed
- **Cloud Protect is set aside for now.** Its pages no longer appear, so the focus stays on migration; the agent and its copy engine now serve migration. Nothing is deleted: copies already kept stay on their datastore. If you installed the Cloud Protect agent on a server, uninstall it from Apps and features (Windows) or with `apt remove neolabs-cloudprotect-agent` (Linux).
- **The agent is now the NeoLabs Agent.** One agent that links a client's server to your Ardoise, starting with migration. Installer, Windows service, tray icon, setup window, Apps and features and the Linux package (`neolabs-agent`) all use the new name. On Windows, installing it replaces the old agent. On Linux, remove the old package first.

## Ardoise 0.9.35

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### New
- **Move to Ardoise (Cloud Protect).** Onboard a protected client onto your hosts in three steps, from the client's Actions menu:
  1. **Servers and when.** Pick the servers and when their final copy runs: now, tonight at 8:00 PM, or a time you pick. Users keep working until then. Moving now during work hours shows a warning first.
  2. **Shut down the originals.** After the final copy, copies stop and Ardoise asks you to shut each office server down and confirm it. The agent's last check-in helps you tell it is off. The agent never shuts a server down itself.
  3. **Start on Ardoise.** The tenant and its LAN (in the office's own address range) are made, and the servers start from their final copies, domain controller first.
- **A moved client is a tenant.** Nightly backup is on from the first night. Copies from before the move are kept 30 days, then removed; Remove old copies now frees the space sooner.

## Ardoise 0.9.34

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### New
- **Disks to copy (Cloud Protect).** On a protected server, More › Disks to copy... lists each disk with its drives, size and space used. Untick the disks you don't need copied: the agent takes no snapshot of them and never reads them, so they cost no bandwidth and no space. The disk the server starts from is always copied. The server row, the client page and the recovery plan show what is left out, because a recovered server starts without those drives.
- **First copy waits 10 minutes after pairing,** so you can leave disks out before anything is sent. Copy now still starts it right away.

### Agent
- The Windows and Linux agents are 0.9.34. Install this version on new servers; it is needed for leaving disks out on Windows.

## Ardoise 0.9.33

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### Fixed
- **Cloud Protect agent installers on updated hosts.** Hosts updated to 0.9.32 (not installed from the ISO) had no agent installers: Download agent for Windows failed, and the PowerShell and Linux lines said the installer is not on this host yet. The update now brings them, and every update is checked to carry every Ardoise file the ISO has.

### Improved
- **Protect servers** has three steps: Client, Copies, Connect. The "Where they run" step is gone: the agent works the same on office, Hyper-V, VMware and cloud servers. The address hint on Connect says what to enter when the server is at another site.

## Ardoise 0.9.32

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### New
- **Cloud Protect (disaster recovery).** Keep an up-to-date copy of each client's servers on your hosts and run them here the moment theirs fail. In the navigator, under Cloud Protect:
  - **Protect servers.** Pick or add the client, then install the NeoLabs Cloud Protect Agent on each server (Windows installer, one PowerShell line for ScreenConnect or Pulseway, or a Linux package) with the pairing code Ardoise shows. The first copy sends the whole server, then only what changed, every 15 minutes to once a day. The agent only reads the server: nothing on it is changed, no port is opened, no restart is needed, and it runs at background priority with a work-hours bandwidth limit.
  - **Daily boot check.** Once a night the newest copy of each server is started in a closed network and its screen is saved. The client page shows the screenshot, Booted or Did not start with the reason, and the last 10 days.
  - **Recover.** Pick the servers and the copy (by default the newest one that booted). Ardoise makes a tenant for the client with its own LAN in the office's address range and gateway, builds the VMs with their own names, MAC and fixed addresses, and starts them in order. A domain controller starts unplugged until you confirm the office one is off. The tenant is the client's home on Ardoise from then on.
  - Copies are never changed once stored; every copy is kept 7 days, then one a day for 30 days.
  - **Safe pairing.** The pairing code never travels over the network: the agent proves it knows the code for this host's certificate and only talks to that host afterwards. The PowerShell and Linux lines check the installer before running it. To move a server to another client, use Pair again on the server's More menu.

### Improved
- **Edit settings › VM Options** now uses tiles like Virtual Hardware and fits without scrolling. Both tabs keep the same window height.

## Ardoise 0.9.31

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### New
- **NeoLabs Ardoise.** The product now carries its full name and the NeoLabs Orbit mark: on the sign-in page, the top bar, About, the browser tab and its icon, the host console screen, the boot screen, the boot menu ("Install or upgrade NeoLabs Ardoise") and the installer. Buttons and links use the NeoLabs cyan.
- **Change a tenant's network after setup.** Tenant › Network shows every setting of each of its LANs, with two buttons:
  - **Edit network** changes the address range, gateway, VLAN, DHCP range and DNS. Reservations, port forwards, DNS servers and rules in the old range move to the new one. It shows which VMs get their new address from DHCP and which have a fixed address to change inside the VM. A new VLAN needs the network's VMs shut down first.
  - **Rebuild network** starts the network over with a new range (and VLAN). No VM is deleted and they stay connected; port forwards, reservations, rules, VPN devices and the Tailscale sign-in are removed. You confirm by typing the tenant's acronym.

### Changed
- **No client accounts.** Tenants no longer have their own sign-ins: the Users tab, Invite user, the client portal and "Tenant admins may create VMs" are gone. You manage every tenant's VMs. Client accounts left on a host are kept on disk but can no longer sign in; deleting the tenant removes them.
- The monthly usage report email stays available and is off unless you turn it on.

## Ardoise 0.9.30

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### Improved
- **Faster pages.** Clicking around no longer flashes a blank "Loading..." page: the page you were on stays, dimmed, until the next one is ready. A tenant's Summary and Virtual machines open at once with what was shown last time, then refresh quietly. The Virtual Machines list and tenant pages ask the hosts for less.
- **Deleting big files no longer slows the host.** Removing old backups or a large file in the datastore browser now frees the space in steps, at low disk priority, so running VMs and the host stay responsive.
- **Guest OS** no longer repeats the version (for example "Ubuntu 26.04.1 LTS").
- **Ardoise host** shows as the Guest OS of a VM marked as an Ardoise host.
- **Tenants list:** the VLAN column uses the normal font and says None when there is no VLAN.
- **New tenant, step 3:** memory over the cluster shows in amber again.
- **No slogan.** The slogan is gone from the console screen, text console, installer, sign-in page and README.

### Behind the scenes
- **Release gate.** Every build now checks, before anything is published, that all tests pass, the version matches everywhere, the installer and upgrade checks pass, and nothing customers see names internal servers.

## Ardoise 0.9.29

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### New
- **Virtual Machines as a tree.** Your own VMs grouped by host, then each tenant as its own group. Every group opens and closes, with Open all and Close all. Searching opens the groups that match.
- **One VM row everywhere.** The cluster list, host lists and tenant pages show the same columns in the same order: name, status, running for, host, used space, guest OS and IP address.
- **VM icons set by themselves.** Windows and Linux keep their icons. Hosts running inside a VM (Ardoise, Proxmox VE, ESXi, Hyper-V) get a purple Hypervisor icon, and anything else a gray Other icon.
- **Sign in with Tailscale.** On a tenant LAN's VPN tab, the tenant signs in to their own Tailscale with a link or a QR code. Each tenant joins its own tailnet. After sign-in, the page shows the two steps left in the Tailscale admin console (approve the route, turn off key expiry) and checks them. The OAuth client stays available for clusters.
- **Tenants in the navigator.** Every tenant is listed under Tenants with its VM count. The "Viewing" switch is gone.

### Improved
- **VM addresses on real hosts.** The address finder now hears VMs whose ports are plugged into a virtual switch, as on every real host.
- **Installer:** one color set on every screen, each disk says what is on it (and the installer media is never offered), the boot menu reads "Install or upgrade Ardoise", the license fits its window, "installer media" instead of "USB drive", and the installer ejects the CD by itself before it restarts.
- **Tenant Settings** has the New tenant look: color swatches, units inside the fields and a Nightly backup switch. The tenant page gains Network and Backups tabs.
- **Create VM** starts on "None (your own VM)", shows units inside the fields and the VM's icon, and shows the Windows note only for Windows.
- **Ardoise host in Edit settings.** A nested Ardoise made before 0.9.28 can be marked as an Ardoise host: no guest tools offer, Hypervisor icon.
- **New tenant, step 3:** going over the cluster's vCPUs reads calmly (that's normal), memory over the cluster shows in amber, and the hints line up.
- **New tenant, Review:** one font throughout.
- **Console screen:** Memory is drawn on a fixed scale like CPU, so the line's height matches the number.

## Ardoise 0.9.28

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### New
- **New tenant in four clear steps.** Company, Network, Resources and backups, Review. Each step shows where you are and what comes next. The Network step can create the tenant's LAN with its router in one go, after checking on every host that the VLAN is free and the range doesn't overlap your networks. The Resources step shows how much of the cluster each limit uses. Review lists exactly what will happen.
- **Tenants are for MSP admins only.** Creating a tenant sends no email and creates no account. Client staff never get a sign-in on your hosts.
- **Upgrade from the ISO.** Booting the Ardoise ISO on a host that already runs Ardoise offers Upgrade, which keeps your VMs, settings and license. Erase and install is still there. An older ISO refuses to upgrade a newer version.
- **VM addresses without guest tools.** The VM page shows a VM's IPv4 address as soon as the network sees it, marked "from the network".

### Improved
- **VirtIO by default** for Linux VMs and nested Ardoise hosts. Windows is unchanged.
- **Ardoise running as a VM** gets no guest tools disc or Install link: "Not needed for an Ardoise host".
- **Guest tools status** now says Running, Installed but not running, or Not installed.
- **Console screen:** Memory has its own graph like CPU, and memory reads in GB everywhere.
- **"Before that" is now "Previous run"** on the VM page.
- **Examples use example.com** in every field.
- **Clearer update failures:** a failed update says whether the previous version was put back, and where the log is.

## Ardoise 0.9.27

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### New
- **Networking has two parts.** Host Network is today's page, unchanged: port groups, virtual switches, physical NICs, TCP/IP, firewall and Tailscale. Tenant Networks shows every tenant's LANs and VPN in one place.
- **Tenant LANs with a built-in router.** New LAN gives a tenant its own private network on its own VLAN, with a gateway, DHCP, DNS and internet access. Ports, Firewall and VPN tabs on each LAN. The router runs on one host and moves to another host by itself if that host goes down. A LAN's range can't overlap your office network, another LAN or the tenant's VPN ranges. Existing tenant VLANs show as LANs with the router off.
- **WireGuard VPN, included.** Up to 25 devices per LAN. Each device's settings are shown once as a QR code and a file. The VPN address can be a host name, and Ardoise checks the site's public address every 15 minutes and alerts you when it changes.
- **The tenant's own Tailscale.** Join a LAN to the tenant's tailnet. The tile shows the exact settings to approve the route automatically, so it keeps working when the router moves to another host.
- **Tenant users see Networking too,** limited to their own LANs, VMs and VPN devices.

### Safety
- Routers never sit on your office network, never answer for your office gateway or a host, and start with all traffic blocked until their firewall is loaded.
- Updates and service restarts keep routers running. Only one host runs a router at a time.
- Hosts with no LANs are not changed. The host's own firewall is never changed.
- Rolling back to 0.9.26 removes the routers cleanly.

## Ardoise 0.9.26

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### New
- **Every screen fits iPhone, iPad and desktop.** The VM list shows each VM as a clean card on iPhone, with its full name, status, running time, used space and guest OS. On iPad and phones held sideways the table scrolls as one piece inside its card. The Host summary puts one fact per line and each chart in its own tile. Buttons are easy to tap, dialogs fit phones held sideways, and long lines such as Startup order wrap instead of being cut off.
- **Backups named after the VM.** Each backup is a folder named after the VM and the date and time, holding the VM's settings and disks under its own name, with a HOW-TO-RESTORE.txt in each VM's folder. Older backups keep working.
- **Backups page grouped by VM.** Folders that open and close, Restore, Browse and Delete on each backup, and the last 10 days as colored dots (backed up, warning, failed, none) with a legend.
- **One folder per cluster or host on shared storage.** On a NAS datastore, a cluster or host keeps its backups, settings backups, ISOs and templates in its own top folder, so it is clear whose files are whose. A one-time "Organize datastore folders" task moves older files that clearly belong to this cluster or host, and leaves anything else where it is. In a cluster it waits until every host runs 0.9.26.
- **Restore any backup on the NAS, on any host.** Backups made by another host on the same shared storage are listed with the host that made them and a health check. Restore one as a new VM on this host after a compatibility check, choosing its name, datastore and networks. The original backup is never changed. Register VM on a backup folder now offers to restore it.
- **Guest OS set automatically.** Create VM picks Windows or Linux from the installer ISO. Once the guest tools run, a VM left as Other or set to the wrong family is corrected (it applies at the next power off). A family you chose yourself is never changed. Imports and migrations bring the right family too.
- **Tenants: Company acronym.** The New tenant form suggests the acronym from the company name (for example NWT for Northwind Traders) and accepts 2 to 10 letters or digits in any case. It can be changed later under the tenant's Settings.

### Fixed
- **"More" menus on phones** stayed closed when tapped. They open now.
- **Renaming a VM** no longer stops its backup and snapshot jobs.
- **Imported disks and OVF files** no longer come in as guest OS Other when the source says what they are.

## Ardoise 0.9.25

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### New
- **Live updates.** Pages update by themselves the moment something changes: VM power state (Starting, then Running), tasks and their progress, the host summary, storage, backups, alerts, and every host of a cluster. Nothing reloads and open dialogs stay as they are. If the connection drops, a small "Reconnecting…" note shows and pages use your refresh timer until it is back.
- **How long each VM has been running.** A "Running for" column in the VM list, a "Restarted" tag for 24 hours after a restart nobody made from Ardoise (for example Windows restarting after an update), and a "30+ days" tag when a VM is due for patching. The VM page shows the last restart and how it happened. Both limits can be changed in Host › Manage › System.
- **Idle sign-out is yours to set.** Host › Manage › Security: 15 minutes up to 8 hours, applied to every host of a cluster. Each person can still choose a shorter time.

### Fixed
- **Moving a powered-off VM keeps its disk thin** and copies only real data, so it is faster and uses no extra space.
- **Used space shows right after a move.**
- **A normal restart shows no "libvirt-guests" error;** VMs still shut down first.
- **Cluster host tiles:** the address uses the same font as the other details.

## Ardoise 0.9.24

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### Fixed
- **The host console always stays visible.** The graphics that drive the host's screen always stay with Ardoise and can't be passed through, with no override. To pass a GPU to a VM, install a separate graphics card. Hosts that had passed their console graphics to a VM get it back at the update, with a notice; a running VM keeps running and the device is removed from its settings at its next power on.
- **The new host console no longer goes black** when the graphics driver takes over the screen during startup, and it uses a fraction of the CPU.
- **NAS datastores reconnect by themselves** after the NAS or the network comes back, and Try again works.
- **You stay signed in while you work.** The session renews as you use the web client, and signing in again returns you to the same page with dialogs closed.
- **Install tasks finish cleanly** and only one install runs at a time.
- **Cluster updates are offered when any host is behind**, and the cluster says when every host runs the same version.
- **Safer passthrough:** every way a VM starts checks its devices, and passthrough settings are saved safely through power loss.

### New
- **Ardoise boot screen** on every start, including safe starts. If a start takes longer than usual, press Esc to see what's happening.
- **Restart for a new kernel** without a full update, when a host has one waiting.
- **VM startup order:** set each VM's start position in VM Options, with Change order.
- **Notifications at the top center**, color coded, with a timer line.

## Ardoise 0.9.23

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host. Hosts that need a new kernel restart during their turn while their VMs are on the other hosts.

### Fixed
- **A host with PCI passthrough always comes back after a restart.** Passed-through devices are now handed to their VMs as the host starts, before the host ever uses them, instead of being taken away from a running driver. The network and the web client no longer wait for passthrough. A host whose only graphics card was passed through could stop at a dark screen and never reach the network.
- **Automatic safe start.** If a start doesn't finish, the next one skips passthrough by itself and the Host page says so, with Turn passthrough back on. The boot menu also has "Ardoise (safe mode: no passthrough)".
- **Every host gets the same kernel.** The kernel package is kept on new installs and added by the update when it is missing, and Update all hosts restarts a host when it installed a newer kernel, so it really runs it.
- **The Host summary shows each host's own management address** when you view another host of the cluster.
- **The system log no longer fills with password agent lines** every 10 seconds.

### New
- **The host console is protected.** The graphics card that shows the host console can't be passed through by default ("Used by host console"), so the console stays visible. A host with only one graphics card can still pass it through after typing the host name; the Host summary then shows "Console passed to VM" and the boot menu shows the host's name and address. Administrators can turn this choice off.
- **A new host console.** A cleaner screen with the host name, management address, status, VMs, and live CPU and memory, readable on 4K monitors. Over SSH and on basic displays, the text console is used, with a larger font on wide screens.
- **Kernel and BIOS differences** between hosts are flagged in Cluster › Updates.
- **An email when a cluster host stops answering** for 3 minutes (20 in maintenance mode), and one when it is back.
- **Last shutdown** on the Host summary: clean, or unexpected (power loss?).

## Ardoise 0.9.22

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### Fixed
- **Update all hosts brings the last host's VMs back.** The host you are signed in on goes last; its VMs stayed on the other hosts because they refused the move back for the few seconds before they saw it out of maintenance mode. Ardoise now tries again for up to three minutes, and the card says why if a VM still isn't back.
- **One row per VM during a live move.** While a VM moves, the list showed it twice: running where it was and paused where it is going. It now shows once, "Moving to ardoise-02", and the arriving copy can't be powered on, off or deleted until the move ends.
- **The cluster update card shows its progress** every few seconds while it runs, whatever the auto-refresh setting.
- **Recent moves** keeps its list when a host restarts (an update, for example) instead of saying "No VM moved yet".
- **A VM that just started or arrived** shows "—" for its CPU and memory until it is first measured, instead of 0.

## Ardoise 0.9.21

**Update (keeps your VMs):** Cluster › Updates › Update all hosts, or Host › Manage › Updates on each host.

### New
- **Backups follow a moved VM.** When a VM moves to another host (by hand, in maintenance mode or during Update all hosts), it leaves its backup jobs on the old host and joins the job of the same name on the new host, which is made with the same schedule, number kept and datastore when it isn't there yet. Backups made so far stay where they were and can still be restored there. The move's event says what happened.
- **Shared datastores for backups.** A new backup job in a cluster lists the datastores every host mounts first, marked "every host", and picks one by default, so backups stay in one place wherever the VM runs.

### Fixed
- **Consoles of VMs on another host** of the cluster opened and closed at once ("This console is closed"). The screen and the text console now open from any host.
- **Switching hosts in the navigator:** clicking another host while on a Host page now opens it, without going through the cluster first.
- **Update all hosts** found no update until the host checked by itself once a day: Cluster › Updates checks when it opens and has a Check for updates button.
- **A backup of a VM that moved away** says which host it runs on now, instead of "VM not found".

## Ardoise 0.9.20

**Update (keeps your VMs):** Host › Manage › Updates › Update now on each host, or Cluster › Updates › Update all hosts (every host needs 0.9.19 or later for that).

### New
- **Time zone help.** When a host's time zone isn't your browser's, the Host page says so, with one button to use your browser's zone (nothing changes until you press it). Cluster › Settings › Time zone shows every host's zone and sets one zone on all of them; each host keeps its own time servers.
- **Setup checks licensing again by itself.** Right after a host starts, its network may not be up yet: the Welcome screen now checks again every few seconds and turns on "Get a free Community key" as soon as licensing answers. It says why it can't reach licensing, and has Try again.
- **Browser tabs name the host** ("ardoise-02 · Ardoise"), so several hosts are easy to tell apart.

### Better
- **Moving VMs:** the progress shows the disk copy and the memory copy apart, in GB with the speed, and the VM list shows the VM on its new host as soon as the move ends.
- **Update all hosts** checks first that every host can move VMs (0.9.19 or later) and says which one to update by itself, instead of stopping halfway.
- **After a drop to Community**, VMs keep running and can still be edited and started; only adding more vCPUs than Community allows is refused.
- **Creating a cluster:** if creating fails, try again without adding the hosts back. The version check only ever suggests updating the older host.
- **Installer:** a disk from an earlier install (Proxmox and other LVM or RAID setups) is released before it is erased, so the install no longer stops at "partprobe".
- **Tailscale setup:** the connect dialog asks for an OAuth client with only the tag tag:ardoise, and the policy rules it shows let that tag own tag:ardoise-migrate, so Tailscale makes both kinds of keys.

### Fixed
- The user menu names the host you signed in on, also while you look at another host of the cluster.
- The Ardoise Converter's source choice (this network or over Tailscale) shows which one is picked.
- Tenant hosting on a not-for-resale or trial key says it is not billed.
- The Tenants page says "one host" on a host that is not in a cluster.
- The setup's "Set a fixed address later" shows only when the address comes from DHCP.

## Ardoise 0.9.19

**Update (keeps your VMs):** Host › Manage › Updates › Update now on each host, or Cluster › Updates › Update all hosts.

### Fixed
- **Moving VMs between cluster hosts.** Every move to another host stopped at "Connecting to the other host" with "can't reach the other host's hypervisor". Moves now connect, live or powered off, with or without copying the disks.

## Ardoise 0.9.18

**Update (keeps your VMs):** Host › Manage › Updates › Update now on each host, or Cluster › Updates › Update all hosts. The update installs Tailscale when the host can reach the internet; it stays off until you set it up.

### New
- **Ardoise Converter: Windows or Linux machines into VMs.** Migration › New migration › Windows or Linux machine copies a running server, desktop or laptop (physical, or a VM on any other hypervisor or cloud) into a new VM on this host. Ardoise gives you one command to paste on the machine: PowerShell for Windows (ScreenConnect backstage, a remote console or an RMM script) or a shell command for Linux. Nothing is installed in Windows and nothing needs signing. Windows is copied live from a Windows shadow copy, so users keep working and files, SQL and Active Directory stay consistent; Linux is copied live with no snapshot, so stop databases and busy services first. Only used space is sent, compressed, and the copy picks up where it stopped when the connection drops. Then the usual guest preparation adds the VM drivers, the VM can keep the machine's IP address and MAC address, and the boot check starts it with its network unplugged. Windows Server 2012 R2 and newer, Windows 10 and 11; Ubuntu, Debian, Red Hat, Rocky and Alma with Python 3 and lsblk 2.27 or newer (not CentOS or RHEL 7). If the Ardoise service restarts during a copy, the machine sends again what was lost and carries on. Cancel copy on the Migration page stops a copy.
- **Migrate from other locations over Tailscale.** Networking › Tailscale puts the host on your own tailnet (free or paid plan) with an OAuth client or auth keys, so you can also manage it from anywhere. A migration from another location installs Tailscale on the machine (Windows 10 or Server 2016 and newer) with a one-time key; with the policy rules Ardoise shows, it reaches only this host's migration port, shows the upload speed and the time it will take, can hold back during the site's business hours, and removes Tailscale when the copy ends (a Tailscale the machine already had stays).

### Fixed
- **Updates card** no longer says Up to date right after a restart or when a check failed: it keeps what the last check found, and says Not checked yet or Couldn't check.
- **Upload percent** in the Datastore browser matches Recent tasks.
- **Greyed-out actions say why**, for example "Shut down the VM to delete it" or "Administrators only".
- **Host page** shows the ISO library by its datastore name.
- **Sign-in for non-administrators** without a license no longer links to the website; it says to ask an administrator.

## Ardoise 0.9.17

**Update (keeps your VMs):** Host › Manage › Updates › Update now on each host, or Cluster › Updates › Update all hosts.

### New
- **Protect console for Linux VMs with a graphics card.** With a graphics card passed through (an integrated one above all), Linux's screen driver can slow to a crawl and hold the console while it does. Services that use the console, SSH among them, then wait forever. A Linux VM with a graphics card now shows Protect console on its Summary. Through the guest tools, Ardoise switches the guest to Linux's simple built-in screen driver and turns on the Text console login prompt, then restarts the guest if you want. The graphics card itself isn't touched. Undo it from Actions.
- **The Text console login prompt turns on by itself.** Linux looked for consoles before the text console showed up, so it could stay blank. Once the guest tools answer, Ardoise turns the login prompt on in the guest, one time, and it stays on through restarts. Edit settings › VM Options › Console › Login prompt turns this off. If the Text console is still blank, a bar at the top offers Turn on the login prompt. The Linux guest tools disc does it too.

### Fixed
- **Shut down and Restart guest OS no longer hang the VM page.** Ardoise used to wait on the guest tools while they were busy shutting the guest down, so the page stayed on Loading. Now the request returns at once, and anything the guest tools can't answer within a few seconds shows as Busy. The page says Shutting down, and if the guest is still running after 5 minutes it offers Power off now. It never powers off by itself.

## Ardoise 0.9.16

**Update (keeps your VMs):** Host › Manage › Updates › Update now on each host, or (new) Cluster › Updates › Update all hosts. Linux VMs get the text console from their next power off and on.

### New
- **Update a whole cluster with one button.** Cluster › Updates lists every host's version and what happens to its VMs. Update all hosts does them one at a time: the host's VMs move to the others, it updates and restarts if needed, comes back healthy, and its VMs move back. You choose the order; the host you are signed in on goes last. VMs that can't move (local disks, PCI devices) shut down and start again after, or that host is skipped, as you choose. Stop after this host ends it cleanly, and the job carries on by itself after this host's own update.
- **Text console.** A plain terminal next to the screen in the VM console (Screen and Text at the top). It doesn't use the video card, so it keeps working when the screen can't, such as a VM with a graphics card passed through. Linux shows a login prompt on it by itself. It's on for every Linux VM from its next power on; Edit settings › VM Options › Console turns it off. Paste text, Send keys and the keyboard work in both.
- **Guest tools for Linux without internet.** Install guest tools on a Linux VM puts a guest tools disc in its CD/DVD drive with the guest agent for Ubuntu 22.04 to 26.04, Debian 12 and 13, and Red Hat, Rocky and Alma 8 to 10. Copy the one command, or press Type it in the console. The network can stay unplugged. Ardoise ejects the disc once the agent answers.
- **Windows setup answered when deploying from a template.** For Sysprep templates, Deploy VM can set the computer name (the VM's name), time zone, Administrator password, product key and join a domain. The answers ride on a small disc only that VM sees; Ardoise removes it once the VM is up, and the passwords are not kept.
- **Configuration copies to cloud storage.** The nightly configuration backup can go to cloud storage that speaks the S3 protocol, from any provider, so a host that is lost can be rebuilt from a copy kept elsewhere. Test connection checks the key first. Copies are encrypted with the backup passphrase before they leave the host, and the key is kept encrypted on the host.
- **Firmware ROM file for PCI devices.** The few graphics cards that only start in a VM with their own ROM file can use one from a datastore (Edit settings › PCI device › Firmware ROM).

### Fixed
- **Edit settings follows the VM.** It no longer says Running for a VM that was shut down while the window was open (or the other way round).
- **Cluster actions for another host reach that host.** Entering or leaving maintenance mode, moving VMs and starting VMs elsewhere from the cluster page now always act on the host you picked.
- **A VM with a graphics card passed through** shows a note on its Summary: the screen can stop updating, and the Text console always works.

## Ardoise 0.9.15

**Update (keeps your VMs):** Host › Manage › Updates › Update now, on every host of a cluster.

### New
- **Send keys** in the VM console: the shortcuts your computer keeps for itself, sent to the VM in one click. Windows: Ctrl+Alt+Del, Windows key, Alt+Tab, Alt+F4. Linux: Ctrl+Alt+F1 (login screen), Ctrl+Alt+F2, Ctrl+Alt+F7 (back to the desktop), Ctrl+C. Send Ctrl+Alt+Del moved into this menu.
- **On-screen keyboard** in the VM console: a full keyboard under the screen; click any key. Ctrl, Alt, Shift and Win stay held until the next key, so Ctrl, Alt, F1 sends Ctrl+Alt+F1. On a phone the keys are sized to fit.

## Ardoise 0.9.14

**Update (keeps your VMs):** Host › Manage › Updates › Update now, on every host of a cluster.

### Fixed
- **Unplugged network cards now really stay unplugged.** A VM started with its network unplugged (a migration's boot check, or Connected unticked while it was off) could still send and receive traffic. Ardoise now cuts the cable in the running VM itself on every start, plug-in and unplug, checks it again every 5 seconds, and stops a VM that should be unplugged when it can't be. Ticking Connected brings the network back at once.
- **Adding drivers during a migration or import works again.** It stopped with "not a datastore folder", so migrated VMs kept SATA disks and E1000e network cards. A problem like this now shows on the migration's row and in its boot check, not only in the log.
- **Boot checks are honest about Linux.** When the guest agent never answers and only the screen stopped changing, the check says Likely started (not Passed) and asks you to look at the console.
- **Migration sizes** show what the disks really hold (the source often reports a few KB for a VM that is off), and the list shows datastores by their name.
- **The VM page** picks up a VM that was shut down from inside within 5 seconds.
- **Nothing cut off:** long disk models, VM names, guest OS names and notes in Pick VMs wrap instead of ending in "...". Network ports used by a virtual switch read the same on every row of PCI devices.

### New
- **Paste text in the console.** Paste text types what you paste into the VM, one key at a time, for VMs without a shared clipboard.

## Ardoise 0.9.13

**Update (keeps your VMs):** Host › Manage › Updates › Update now, on every host of a cluster.

### New
- **PCI passthrough.** Give a VM a real device of the host: a graphics card or the processor's built-in graphics (hardware video encoding for Plex or Jellyfin), a network port, a USB controller, a Wi-Fi card, a disk controller. Host › Manage › Hardware › PCI devices lists every device with what it is, whether it is passed through, and which VMs use it.
- **Turn on passthrough once per host.** Ardoise turns on the processor's device isolation (Intel VT-d or AMD-Vi), which needs one restart: now, or at the next restart. If the firmware has it off, the page says so and what to turn on in the BIOS or UEFI setup.
- **Toggle passthrough without a restart.** Select a device and press Toggle passthrough: the host lets go of it in a few seconds. A device whose driver can't let go while the host runs switches over at the next restart, and the page offers Restart host. Devices that must move together (an isolation group) are shown before you confirm, and the dialog warns when the host's own screen goes blank.
- **Devices Ardoise needs are locked:** the system disk, datastore disks and the network ports of virtual switches, including the management network. Each shows why. Chipset parts that can't be passed through are under Show all devices.
- **Add PCI device** in a VM's Edit settings (VM powered off), from the devices switched on for passthrough. It shows under Devices and on the VM's Summary.
- **Rules that keep it safe:** a device belongs to one running VM at a time (a second VM is refused at power on, with the name of the one using it); a VM with a device stays on its host (moves and maintenance mode shut it down instead) and takes snapshots without memory; a device is never taken from a running VM; only host administrators can change PCI devices, and tenant users never see them.

## Ardoise 0.9.12

**Update (keeps your VMs):** Host › Manage › Updates › Update now, on every host of a cluster. Tenants and tenant users wait until every host of the cluster runs 0.9.12.

### New
- **Tenants, for MSPs** (Enterprise with the Tenant hosting add-on). One cluster, or one host, can now hold many client companies, each kept apart. A tenant has its own VMs, its own port group (VLAN) on every host, its own limits, its own users, its own backup job and a monthly usage report. Navigator › Tenants lists them with what each one uses.
- **New tenant** walks you through five steps: name and color, network, limits, users and backups, review. The color picker has a color area, hue, hex and RGB, an eyedropper and 24 quick picks, so a tenant can match the client's brand color; it warns when a color is close to another tenant's. Ardoise makes the tenant's port group on every host of the cluster, so its VMs can move between hosts.
- **Limits** for each tenant: vCPUs and memory of running VMs, and the full size of every disk, on or off, counted across every host. Creating, starting, growing or moving a VM into a tenant past a limit is refused with how much is left. A tenant can be limited to some datastores.
- **Move to a tenant** (Virtual Machines › Actions): puts VMs you have into a tenant, and can move their network adapters to the tenant's port group. VMs keep running. A Tenant column and a Viewing switch in the Navigator show one tenant's VMs at a time.
- **Tenant users.** Two roles: Tenant admin (consoles, power, snapshots, restore their own backups, create VMs within the limits, invite users) and Viewer (sees the VMs and their state). They are invited by email with a link that works once, for 72 hours; they choose their own password and set up two-step sign-in, which is always on for them. They sign in at the same address and see only their own company: never the hosts, other tenants, storage, the physical network, the license or updates.
- **Tenant backups.** Each tenant can have its own backup job; every host backs up the tenant's VMs it runs. Tenant admins see their backups, restore them and back up now.
- **Usage report** (Tenants › Usage report): averages per tenant for the month (vCPUs, memory, storage, backup space, VMs, share of time running), counted every hour on every host. Download it as a CSV for your billing system, and have it emailed on the 1st to you and, if you want, to each tenant's contact.
- **Tenant hosting on Licensing:** tenants in use of the tenants your license covers. Tenant hosting is sold by Neo Labs sales (hello@neolabs.cloud): billed per tenant, monthly, from 3 tenants. If it ends, existing tenants keep running; only new tenants can't be made.

### Fixed
- **Nothing is cut off on short screens.** On a laptop screen the page scrolls instead: hardware tables, migration sources and the last cards on a page show in full, and the VM list headers wrap.

## Ardoise 0.9.11

**Update (keeps your VMs):** Host › Manage › Updates › Update now, on every host of a cluster.

### Changed
- **Ardoise Cluster now comes with Professional too.** Professional allows up to 3 hosts in a cluster; Enterprise has no limit on hosts in a cluster. The limit is per cluster, not on how many hosts you license. A cluster that has a Professional host follows the Professional limit, so for more than 3 hosts every host in it needs Enterprise. Community hosts can't join a cluster.

## Ardoise 0.9.10

**Update (keeps your VMs):** Host › Manage › Updates › Update now. Update every host to 0.9.10 before you make a cluster: all hosts in a cluster run the same version.

### New (Enterprise)
- **Ardoise Cluster.** Manage several hosts from any one of them, with no management VM to install. Host › Ardoise Cluster › Create cluster names the cluster and adds the other hosts. Each host is checked before it joins: Enterprise license, same Ardoise version, time, networks and processor. VMs keep running on every host, nothing is erased, and a host belongs to one cluster at a time.
- **Pairing code to add a host.** On the host that joins: Host › Actions › Allow joining a cluster shows a code like 7KQ4-M2XD-P9WF. Type it, with that host's address, under Add host. The code works once, for 10 minutes, and no password leaves the host. You can also add a host with its root password and its two-step code; the password is used once and never stored.
- **Sign in on any host.** The Navigator lists the cluster, each host with its status, and Virtual Machines for all hosts. Open a host to manage it as before: storage, networking, backups, updates and the shell all work through the host you signed in on.
- **One set of users.** Users, roles and two-step sign-in are the same on every host. Add or change a user on any host and the others get it within seconds; a host that was off catches up when it is back.
- **Move VMs between hosts.** Tick VMs in Virtual Machines, then Move. A running VM moves with no downtime. Its disks stay where they are when they are on a datastore every host sees; otherwise they are copied to the other host while the VM keeps running. A VM that is off moves its files. Each move is checked first (memory, networks, datastore, processor, VM name) and shows in Recent tasks. Moves are encrypted by default (Cluster › Settings).
- **CPU level for VMs** (Cluster › Settings): when the hosts have different processors, every VM sees the same processor features on every host, so it can move while running. VMs pick it up at their next start.
- **Shared datastores.** Cluster › Actions › Add shared datastore mounts one NAS share (NFS) on every host at once, or on none if one host can't.
- **Maintenance mode for a host in a cluster.** Its running VMs move to the other hosts first, to the host with the most free memory unless you pick another. A VM that can't move is shut down and starts again when you exit maintenance.
- **A host that stops answering** shows as Not responding after 15 seconds, with an alert. Its VMs show as Unknown. Ardoise never starts them elsewhere by itself. Cluster › What to do starts VMs with disks on a shared datastore on another host, only when every other host agrees it is down, its run marks have stopped, and you type its name.
- **Recent tasks** shows the tasks of every host, with a Host column.

### Changed
- **Professional covers up to 3 hosts, each managed on its own.** Ardoise Cluster is in Enterprise, with no limit on hosts.

## Ardoise 0.9.9

**Update (keeps your VMs):** Host › Manage › Updates › Update now. The update installs the hardware sensor tools (ipmitool, lm-sensors, dmidecode), which needs internet access; without it, everything else installs and Monitor › Hardware shows disk health only until a later update.

### Changed for every edition
- **Alerts are now in every edition, Community included:** email, Microsoft Teams, Slack and the weekly health email. Before 0.9.9, email alerts needed Professional. SNMP and remote syslog stay in Professional and Enterprise.
- **Export is free in every edition.** A VM can always leave the host as an OVA or OVF, also on Community and after a license ends. Import and migration stay part of Professional.

### New
- **Two-step sign-in.** After the password, Ardoise asks for the 6-digit code from an authenticator app on your phone (any app that shows 6-digit codes). Set it up under your name › Settings › Account: scan the code or type the key, type the code it shows, then save the ten recovery codes, shown once; each signs in once if you lose your phone. "Don't ask again on this browser for 30 days" is a tick box at sign-in; it ends when two-step is reset or turned off, or the password changes. **Administrators need it by default:** an administrator without it is asked to set it up right after the password, nobody is locked out by the update. The same goes for scripts that sign in to the API: until two-step is set up for that account in a browser, they can read but not change anything. Host › Manage › Users shows who has it, the rules (administrators, or everyone) and Reset two-step for a lost phone; every reset is in Recent tasks and can alert. Wrong codes count toward the account lock. **Every administrator lost their phone?** At the host's console: System Customization › Reset Two-Step Sign-In (or `ardoised two-step-reset <user>` as root). Neo Labs cannot reset it for you.
- **Hardware health** (Host › Monitor › Hardware): power supplies, fans, temperatures, memory and disks in six tiles, with each disk's health, temperature, wear, hours on and reallocated sectors, and the sensors. Connect the server's management controller (iDRAC, iLO or any Redfish or IPMI controller, a read-only account is enough) with Test; its certificate is trusted only once you tick "Trust this certificate", and the password stays on the host. Without a controller Ardoise reads what the host itself sees. Hardware alerts (power or fan failure, temperature, memory errors, disk health) are on for every host. The Host page gets a Hardware tile, Licensing and Updates share one Connected services tile, and a hardware warning turns Normal amber.
- **Configuration backup** (Host › Manage › Configuration backup): one encrypted file with the network, firewall, datastores, users and roles with two-step sign-in, alerts, license, time, web certificate and every VM's settings (never the disks: Backups has those). Download one with your own passphrase. A copy is also saved every night at 2:00 AM (the last 14 are kept) to a NAS datastore when there is one; on a local datastore the page warns that a failed host takes the copy with it. **Restore from a file** shows what changes in each area and asks you to type the host name; the settings from before are saved first, VMs keep running and the services restart for about a minute. A file from another host keeps this host's name, addresses, certificate and license.
- **Alerts in Microsoft Teams and Slack**, next to email, for the same events; each channel can send everything, or only Critical and Warning. Paste the channel's webhook address and Send test; the address is kept on the host and never shown again in full.
- **Weekly health email**, every Monday at 7:00 AM by default: host, backups, disk space, updates, hardware, alerts and VMs, with a subject that says if something needs a look. Preview it with this week's data. Email server settings moved into Email › Settings.
- **Check that it starts** after a migration or an import (on by default, Professional and Enterprise): the copy starts once with its network unplugged, so it never meets the original on the network. Ardoise waits for the guest agent (up to 10 minutes), keeps a picture of the screen and shows the result in the Migration list. A copy that passed keeps running unplugged until you press Plug network in; one that failed keeps running so you can look at it, with the likely cause.
- **Passwords and keys kept on the host are encrypted.** Email passwords and API keys, migration source passwords, chat webhook addresses, the management controller password and the backup passphrase are encrypted with a key that never leaves the host. Ones saved before are encrypted by themselves on the first start after the update; nothing to do. (SMB datastore credentials stay in their owner-only file, which the system reads when it connects the share.)

### Fixed
- **Typing just the address works.** Opening `192.168.1.10` without `https://` used to sit on a blank page (Safari on iPhone tries plain `http://` first and waited until it gave up). Port 80 now sends the browser straight to the secure page, and closed ports answer "no" at once instead of making a device wait. Set `http_redirect_port = 0` in `/etc/ardoise/ardoised.toml` to turn the redirect off.
- **Host page charts** show their "Last hour / Peak" line again on a 1440 × 900 screen.
- **Email errors in plain words.** When the email service refuses an alert (a sender it does not allow, a wrong API key, an address on its do-not-send list, a rate limit or an outage), Monitor › Notifications says what happened and what to do, instead of showing the service's raw answer.

## Ardoise 0.9.8

**Update (keeps your VMs):** Host › Manage › Updates › Update now.

### New
- **Welcome window on a new host.** The first sign-in walks you through five steps: get a free Community key (enter your name, email and country; the key arrives by email) or paste a key you have, then set the time zone, time server and host name. Nothing to set up for email: Neo Labs licensing sends the key.

### Fixed
- **No more sign-out when the host is slow to answer.** If the host didn't answer the session check in time (for example while a NAS share was waking up), the portal signed you out. Now it waits and asks again; only the host can end a session.
- **A slow or cut-off answer no longer breaks the page** (the red "Cannot read properties of null" message): it is retried, and the page reconnects by itself once the host answers.
- **"Still there?" shows in the browser tab title too,** with the seconds left, so you see it while working in another tab.
- **Lost connections are recorded.** When the web client loses the host and gets it back, the host's log says which request failed, why, and for how long.
- **Updates page** shows a new version right after Help › Check for updates finds it (it used to say "Up to date" until you reloaded).
- **Host page** shows a datastore's new name after a rename.
- **Long install media names work.** Create VM refused an ISO with a name over 63 characters (Microsoft's Windows Server ISO, for one). File names in datastores can now be up to 200 characters.

### iPhone, iPad and Mac
- **No more zoomed, sliding pages on iPhone.** Text boxes are 16 pt, so Safari no longer zooms in when you tap one (it used to zoom in at sign-in and stay zoomed).
- **iPhone:** tabs are one row of pills you can swipe, with the open one in view; crowded toolbars keep what fits and put the rest under More; virtual machines and every table show as cards; windows open full screen with their buttons at the bottom; Recent tasks is a small button in the top bar with a running count.
- **Mac and laptops:** every page fits the window from 1280×720 up; long lists scroll inside their own card.
- **Datastore browser:** the upload progress sits in the bottom bar, so the page no longer scrolls while an ISO uploads.
