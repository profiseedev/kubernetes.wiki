Welcome to the Profisee Platform deployment wiki!

##### Table of Contents  
[Upgrade from one version to another via Azure portal](#Upgrade from one version to another via Azure portal)  


## Upgrade from one version to another via Azure portal

    Goto the kubernetes cluster
    Click on Workloads (preview) on left under Kubernetes resources
    Click Stateful sets
    Click on profisee
    Click on YAML on left
    Replace the value for image: to use the new release
	Note the image names have changed going forward.  They are always profiseeplatform:releasename.version.
	Example
           2020R1.0		
             Old - 'profisee.azurecr.io/profisee2020r1:0'
	     New - 'profisee.azurecr.io/profiseeplatform:2020r1.0'
	  2020R1.1
	    Old - 'profisee.azurecr.io/profisee2020r1:1'
	    New - 'profisee.azurecr.io/profiseeplatform:2020r1.1'
          Going forward
            profisee.azurecr.io/profiseeplatform:2020r2.0
    Click Review + Save
    Check confirm
    Save
