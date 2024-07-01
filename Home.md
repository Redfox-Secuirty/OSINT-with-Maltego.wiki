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

![image](https://github.com/Redfox-Secuirty/OSINT-with-Maltego/assets/173128884/7f200dba-c854-4e83-8d53-afd7ed93d437)

