
##### Table of Contents  
[Upgrade from one version to another via Azure portal](#UpgradePortal)  
[Verify the deploymnetl](#Verify)  
......    
<a name="UpgradePortal"/>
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

## Verify:

1.  Open up cloud shell
    
    Launch Cloud Shell from the top navigation of the Azure portal.
    
    ![CloudShell](https://docs.microsoft.com/en-us/azure/cloud-shell/media/quickstart/shell-icon.png)
  
2.  Configure kubectl

        az aks get-credentials --resource-group MyResourceGroup --name MyAKSCluster --overwrite-existing
    
3.  The initial deploy will have to download the container which takes about 10 minutes.  Verify its finished downloading the container:

		kubectl describe pod profisee-0 #check status and wait for "Pulling" to finish

4.  Container can be accessed with the following command:
    
        kubectl exec -it profisee-0 powershell

5.  System logs can be accessed with the following command:

		#Configuration log
		Get-Content C:\Profisee\Configuration\LogFiles\SystemLog.log
		#Authentication service log
		Get-Content C:\Profisee\Services\Auth\LogFiles\SystemLog.log
		#WebPortal Log
		Get-Content C:\Profisee\WebPortal\LogFiles\SystemLog.log
		#Gateway log
		Get-Content C:\Profisee\Web\LogFiles\SystemLog.log

6.  Goto Profisee Platform web portal
	- http(s)://app.company.com/profisee
