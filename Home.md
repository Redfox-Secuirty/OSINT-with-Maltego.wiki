# **What is Maltego?** 

Maltego is an application for data mining that mines open-source data sources and generates graphs for relationship analysis. The graphs simplify the linking of data such as a person’s name, email organizational structure, domains, documents, etc. Maltego is available for Windows, Mac, and Linux, and is bundled with Buscador and Kali, among other OSINT Linux distributions.  

Essentially, it’ll scan a large amount of data and search many open-source websites for you before providing a visually pleasing graph to help you put the jigsaw puzzle together. Furthermore, Maltego is often used as a resource at any point in the investigation, but if your goal is to find a domain, it is best to start mapping the network with Maltego from the beginning. 

## **What exactly does Maltego do?**
 
As a tool, Maltego is a program that can be used for investigative purposes by journalists, government agencies, and cybercrime units. Moreover, it shows connections and relationships between pieces of information that might not seem related at first glance.  

This is carried out by mapping entities in the real-world connections between: 

> * People
 
    * Names

    * Email addresses

    * Aliases

> * Groups of people (social networks)

> * Companies 

> * Organizations

> * Websites

> * Internet infrastructure such as: 

   * Domains

   * DNS names 

   * Net blocks

> * IP addresses 

> * Affiliations

> * Documents and files 

Open-source intelligence (OSINT) methods are used to find connections between different pieces of information by searching sources like DNS Enumeration, search engines, social networks, User Enumeration, whois Lookup, various web APIs, and extracting metadata.

## **Installing Maltego** 

**Kali:** [Maltego](https://www.maltego.com/ce-registration/) is already installed on Kali. You must first create an account on the Maltego website. After you set up your account, you will be issued a key granting you access to the Community Edition. 

**Buscador:** If you obtained Maltego through Buscador, it will, in the first instance, appear as a Casefile version. You must first create an account on the [Maltego](https://www.maltego.com/ce-registration/) website. After you create your account, you will receive a key that will convert your Casefile to CE. 

**New Installation:** If you are doing a fresh installation on Windows, Mac, or Linux, Paterva has provided a [step-by-step guide](https://docs.maltego.com/support/solutions/articles/15000008704-installing-maltego). 

### **Getting Started** 

Scroll through the Entity Palette on the left until you select a Domain, then drag it into your blank graph plane.

![image](https://github.com/Redfox-Secuirty/OSINT-with-Maltego/assets/173128884/39b8ce1a-9fc3-4644-a44e-c14372937e9e)

Double-click the domain icon and enter the name of the domain you want to investigate. 

![image](https://github.com/Redfox-Secuirty/OSINT-with-Maltego/assets/173128884/e550bbc6-f262-488c-82d6-de12ad6d187e)

Right-click on the domain icon to bring up the Run Transforms box. We’ll choose Run All Transforms by clicking the tiny fast-forward arrows next to it, but you could capsulize your search by scrolling through the palette and fine-tuning it. 

![image](https://github.com/Redfox-Secuirty/OSINT-with-Maltego/assets/173128884/0c1d439e-d1d3-4ba0-9a60-7269a64866e2)

Right-click and select “Run Transform” and you will notice the graph network structure.

Note: On the left side of the graph panel there are different options available to pick according to one’s choice.

![image](https://github.com/Redfox-Secuirty/OSINT-with-Maltego/assets/173128884/36eb6b81-3666-4e81-a73a-799275fb3c08)

As you can see in the image below, a plethora of information gets displayed, such as DNS servers, related sites, related emails, email servers, and even more detailed connections such as names associated with emails and phone numbers.

![image](https://github.com/Redfox-Secuirty/OSINT-with-Maltego/assets/173128884/42ac3b39-8047-489f-b54c-a94d1e1ab4cf)

Let’s take a closer look at the profile of employee; “John Doe”. Right-click on John’s icon and run All Transforms. 

![image](https://github.com/Redfox-Secuirty/OSINT-with-Maltego/assets/173128884/b6a7fc87-4cbd-4a37-a61c-c7145e89cb22)

When the transforms are finished, it generates a new graph with all of John‘s associated links.

![image](https://github.com/Redfox-Secuirty/OSINT-with-Maltego/assets/173128884/c8769776-d4c7-4866-b701-c31c915903e5)

We can find his Flickr account as well as some other accounts which may uncover more OSINT possibilities for further investigation. 

![image](https://github.com/Redfox-Secuirty/OSINT-with-Maltego/assets/173128884/f8ac8f86-e852-4d15-bf53-d6630add2fce)

### **How to Use Maltego to Run Email Addresses?** 

Create a new graph. 

![image](https://github.com/Redfox-Secuirty/OSINT-with-Maltego/assets/173128884/94fb10a4-1f49-4c6e-85a2-19bfcc8eb7a2)

From the Entity palette look for Email Address and drag and drop it into an empty page. 

![image](https://github.com/Redfox-Secuirty/OSINT-with-Maltego/assets/173128884/f21df30e-b03a-4762-b89b-259851c58ee2)

Double-click the icon and change the email address that we found in graph 1 result, to verify that the email is valid we can run IPQS Tag Transform. 

![image](https://github.com/Redfox-Secuirty/OSINT-with-Maltego/assets/173128884/00f3d76f-b2ab-43f2-b9b6-5e3f2c950b63)

We will check if email has ever been breached by using havibeenpwned Transform and by getting all paste featuring email address 

![image](https://github.com/Redfox-Secuirty/OSINT-with-Maltego/assets/173128884/2fc1bd19-c3eb-45a7-bbf5-121f627a01d0)


