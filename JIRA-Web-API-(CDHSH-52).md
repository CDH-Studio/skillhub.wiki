**SPIKE**: A developer needs to research the capabilities of the Jira REST APIs.

# Findings

Jira REST API allows you to interact with Jira programatically. In this case, the goal is to use the REST API to access the data to automatically generate user profiles and populate project information. Upon research, the following functions were implements using CURL:

1. User
   * Get all users
   * Get user info given the accountId
2. Project
   * Get all projects
   * Get all projects where user is an assignee given the user’s accountId
   * Get project info given project key or id
   * Get all issues of a project given project key or id

The results of the above functions are in JSON which are parseable and allows for efficient extraction of data. The only issue with this is that when there is a large about of data, the max results must be dynamic as the default is set to 50. The JSON can get extremely large when “all users/projects/issues” are being accessed. This could lead to memory issues in the future.

# Implementation and JSON Response

## Get All Users

Curl -
>  curl -D- \                                                  
  -u EMAIL:OAUTH_TOKEN \           
  -X GET \                                                   
  -H "Content-Type: application/json" \                       
  [https://skillhub.atlassian.net/rest/api/3/user/search?username=%20](https://skillhub.atlassian.net/rest/api/3/user/search?username=%20)   



JSON Response -

![](https://lh5.googleusercontent.com/TWjiB0uGKK7BVt3q8tn6feCvFhANlJgaD29Ed0WCQ1TsoosWS0ykiHWQKLpNRSC4HHA2uDH1cmRIQr39JBTH8Zwle9jVi9Uu77gtNR5h6dk7tYYWUMviW0EvAU5EEYGguFUqQsPB)

## Get All Projects

Curl -

>  curl -D- \                                                                                            
  -u EMAIL:OAUTH_TOKEN \                                                    
  -X GET \\\                                                                                             
  -H "Content-Type: application/json" \                                                                
  [https://skillhub.atlassian.net/rest/api/3/project](https://skillhub.atlassian.net/rest/api/3/project) 

JSON Response -

![](https://lh5.googleusercontent.com/PJB3mOxIt0ykUilztm6cMODPiy6tazsCzGqmak6_32ul35nZP0dwWBuSi0kEfnMdHYbsdS7HDHfdfp9PVftr5jWH_tzcyuKFXeQwHWFlUPNPt33oV7c7GN06Bf8x3xEH5Ue_FX51)

## Get User Info (Given Id)

Curl -

>  curl -D- \                                                             
  -u EMAIL:OAUTH_TOKEN \                     
  -X GET \                                                              
  -H "Content-Type: application/json" \                                 
  https://skillhub.atlassian.net/rest/api/3/user?accountId={account_id} 


JSON Response - 

![](https://lh5.googleusercontent.com/VGOAj2F_3ZNfdJ2vRfvvKATV7SqtypDRCmS9mEVYboFN3afpu0sYs25jxyr0FrVjT3cGj9NXXPoom8cKRnM3r_R8Pjt0J_CZHp2Ku_ICyRpJvdSj2MITdE2OnOAFfsM7ha5rpmZl)

## Get Project Info (Given Id)

Curl -

>  curl -D- \                                                                                                             
  -u EMAIL:OAUTH_TOKEN \                                                                     
  -X GET \                                                                                                              
  -H "Content-Type: application/json" \                                                                                 
  [https://skillhub.atlassian.net/rest/api/3/project/{](https://skillhub.atlassian.net/rest/api/3/project/{project id} 


JSON Response -

![](https://lh6.googleusercontent.com/5KtycZ-SQ7FfT60RVNIEZVTeG2nkQwErK8DfwE4a-VWRJWnzxE5nltkvZN5pIYwYEHx7Xerdza6bcxjcxlsbHNtrai5-tFscJuwxknuHfefMwNt5E1pEZVx3ZHgPjyAb_sQNegy2)

## Get Issues where User is an Assignee (Given Id)

Curl -

>  curl -D- \                                                                                                                                 
  -u EMAIL:OAUTH_TOKEN \                                                                                         
  -X GET \                                                                                                                                  
  -H "Content-Type: application/json" \                                                                                                     
  [https://skillhub.atlassian.net/rest/api/3/search?jql=assignee={](https://skillhub.atlassian.net/rest/api/3/search?jql=assignee={userId} 


JSON Response -

![](https://lh4.googleusercontent.com/JkqBtgYufbgGg6ei7uti0NV0fm5c1xZf0WaSP_5_c2OPfLR55e6_NQyuk0teC8ASs5QznKRfvokAePn6AqVpKh7GGEixGsWWjYrBozwx4SAdaSKw1vJWV57zri23FEDH6waDYOee)

![](https://lh4.googleusercontent.com/z34wFJVUR6XuKuBiqTVfVwvb3uewwtE4S4id30OBtWSWopwmmG_rsni__i6piV9sYSXchGQ1fyQ1pDCcpEIBPkxlul8Pge5ETlho2qL4FIDkO3m4pZsLOOjIhTcWwa37q65Kz_hd)

**Get all issues of a project (Given project id/key)**

Curl -
 curl -D- \                                                                                                                                          
  -u EMAIL:OAUTH_TOKEN \                                                                                                 
  -X GET \                                                      
  -H "Content-Type: application/json" \                                                                                                              
  [https://skillhub.atlassian.net/rest/api/3/search?jql=project={](https://skillhub.atlassian.net/rest/api/3/search?jql=project={project id or key} 


JSON Response -

![](https://lh4.googleusercontent.com/nufrcJZk0ssDxih8zYxt00VTUt9ivcVCY1CWZs60bwQkj7dS-ua7SU-CzYb1LsbOtokLwuUq2uNCZt8gcA20f-zYhjG9HxQye6W1oedXFPmSn9LoIlw0sMVLugoX0kR9nRh9rogV)

![](https://lh6.googleusercontent.com/F0RhH7JgKmGFa-K3kWnaUJDASt5lKbReQEaZq9ZSG8qkRfwyWxkfRj0DlWGhce8Qx0kM1iVzDyYXmmo0XotbHZbTY0iQ7xb-ei55Zb6ClSKsKtPIGpiInz9QcawaOOn9TOOtoFJr)