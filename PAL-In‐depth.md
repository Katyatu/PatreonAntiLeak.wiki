## Scripts

### PAL-advprot.sh

> The Advanced Protection script handles the additional methods of bolstering PAL's security efforts.
> > <details>
> > <summary>More info...</summary>
> > wip
> > </details>

### PAL-create.sh
> The Instance Creation script guides the user through the process of creating an instance that PAL will run on.  
> > <details>
> > <summary>More info...</summary>
> > wip
> > </details>

### PAL-delete.sh
> The Instance Deletion script handles deleting registered instances at the user's discretion.
> > <details>
> > <summary>More info...</summary>
> > wip
> > </details>

### PAL-init.sh
> The Initialization script is what (re)boots PAL and launches all registered instances.
> > <details>
> > <summary>More info...</summary>
> > wip
> > </details>

### PAL-installer.sh
> The Installer script handles setting up PAL's folder hierarchy, downloading the latest version, moving files where they need to go, and setting up auto start services.
> > <details>
> > <summary>More info...</summary>
> > wip
> > </details>

### PAL-instance.sh
> The Instance script is essentially what PAL is. With parameters given by the init script, this script handles the routine deleting/generating share links and deleting/posting them through the webhook bot.
> > <details>
> > <summary>More info...</summary>
> > wip
> > </details>

### PAL-kill.sh
> The Kill script handles the termination of all running instances and de-inits PAL.
> > <details>
> > <summary>More info...</summary>
> > wip
> > </details>

### PAL-log.sh
> The Log script gives the user easy access to the logs of each running instance.
> > <details>
> > <summary>More info...</summary>
> > wip
> > </details>

### PAL-manager.sh
> The Manager script is the central control hub for PAL. All other scripts are called through this script.
> > <details>
> > <summary>More info...</summary>
> > wip
> > </details>

### PAL-uninstaller.sh
> The Uninstaller script handles the complete removal of PAL by essentially undoing everything the installer script did.
> > <details>
> > <summary>More info...</summary>
> > wip
> > </details>

### PAL-update.sh
> The Update script upgrades the local PAL installation via uninstall old version/install new version all while preserving existing instances.
> > <details>
> > <summary>More info...</summary>
> > wip
> > </details>


## Services

### MEGAcmd-autostart.service
> The MEGAcmd-autostart service is a helper service that ensures the MEGAcmd server is kept online for PAL to quickly access.  
> > <details>
> > <summary>More info...</summary>
> > wip
> > </details>

### PAL-autostart.service
> The PAL-autostart service triggers the init script once the system is booted, connected to the internet, and MEGAcmd is online.
> > <details>
> > <summary>More info...</summary>
> > wip
> > </details>
