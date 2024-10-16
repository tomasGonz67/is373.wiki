#Student Guide Agile Docs 

## Persona
NJIT Freshman College Student. Passionate about computer cloud, but he/she does not know from where to start. 

## 1.0 Initiative + Acceptance Criteria
As beginner to cloud computing user, student wants to be able to access or visualize the beginner's student guide on how to use kernel, containerization, virtualization, VMs vs Baremetal, Containerization vs Virtualization, WSL, Kubernetes vs Docker, and Docker.

Initiative Criteria: Stories from users below will get tested by playwright in order to ensure automated process works properly and features work along with it in order from github actions to get properly deployed. 

## 1.1 Epic 1 - Kernel + Acceptance Criteria
As a new/returning user, student wants to be able access Kernel article from the recent posts  
### 1.1.1 User Story 1 (https://github.com/tomasGonz67/is373/issues/19#issue-2590049683):
As a user, student wants to be able to find the Kernel article from the home page.
### Acceptance Criteria
In the home page, left side bar titled 'recent posts', article titles appear as links that will redirect user to chosen Kernel article. 

### 1.1.2 User Story 2:
As a user, student wants to be able to access last and upcoming article viewed 
### Acceptance Criteria:
At the end of the pages, a link with the next article name such as "containerization" or "virtualization" will display at the end of it.

## 1.2 Epic 2 - Containerization + Acceptance Criteria
As a user, student wants to be able access Containerization article 
### 1.2.1 User Story 1:
As a user, I want to be able to find the share the article on social media
### Acceptance Criteria:
a 'share' button located at the end of each article will display 
<a> link works properly and redirects user to chosen social media 

### 1.2.2 User Story 2:
As a user, student wants to see the article content organized with proper headings.
### Acceptance Criteria:
The Containerization article is broken into sections using H2 and H3 headings for readability. 

## 1.3 Epic 3 - Virtualization, VMs vs Baremetal, Containerization vs Virtualization + Acceptance Criteria
As a new/returning, I want to be able access the Virtualization, VMs vs Baremetal, Containerization vs Virtualization article 
### 1.3.1 User Story 1:
As a user, student wants to be able to go to the specific article by clicking the heading of the articles
### Acceptance Criteria:
Each heading contains a href link to redirect user to the article selected

### 1.3.2 User Story 2:
As a user, student wants to be able to see the main topics related to the Virtualization article like 'VMs vs Baremetal' and 'Containerization vs Virtualization'.
### Acceptance Criteria:
Main topics will have proper h1 headings to differentiate them from paragraph texts for better visualization. 

## 1.4 Epic 4 - Docker, WSL, Kubernetes vs Docker + Acceptance Criteria 
As a new/returning, I want to be able access Docker, WSL, and Kubernetes vs Docker article 
### 1.4.1 User Story 1:
As a user, student wants to view a comparison table image within the article for quick reference. 
### Acceptance Criteria:
The Kubernetes vs Docker article includes a comparison table highlighting key differences.
The table is clearly formatted and easy to read on both desktop and mobile devices.

### 1.4.2 User Story 2:
As a user, student wants to see today's date on the website when opened. 
### Acceptance Criteria:
A date section will display at the top of each article 