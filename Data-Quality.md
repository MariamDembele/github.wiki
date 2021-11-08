# What is Data Quality?
In a context where the volume of data circulating within the company continues to increase and where the challenges of companies are more and more numerous, having a quality data capital appears as a necessity. Controlling data quality therefore becomes an important issue.

## DATA QUALITY, WHAT IS DATA QUALITY?
Data Quality refers to the ability of a company to put in place actions to ensure that the data in its Information System are correct and sustainable over time. Control of data quality is now an important issue. It is about providing correct, complete, up-to-date and consistent data while putting in place indicators that are inexpensive, understandable and easy to communicate.

The notion of data quality is a generic term describing both the different characteristics of the data but also all the processes used to guarantee these characteristics. Data is said to be of quality when it meets the requirements of its use.

A Data Quality project is an ongoing process intended to be sustainable and evolve with it: it therefore occurs throughout the data chain. It involves a change in the culture of the organization in terms of data governance. It is a real strategy that must become everyone's business, mobilizing the company and all of its work habits.

The Data Quality approach is part of the concept of "garbage in - garbage out", insofar as anything that is wrong when entering a process will be necessary when exiting. Thus, focusing your strategy on data whose level of quality has not been verified will lead to inefficient decision-making with direct impacts on ROI.

## THE ISSUES OF DATA QUALITY: WHY IS DATA QUALITY IMPORTANT?

Poor data quality has serious consequences for the business: data quality problems, in addition to economic damage, generate additional expenses related to rough analyzes and operational disorganization.

The poor quality of the data is mainly due to errors in entering information at the source: there are spelling errors, incorrect codes, erroneous abbreviations, etc. In addition, data that is exact at a given moment may become erroneous at a given time. following a change of situation. Many companies neglect to analyze the quality of their data, which leads to the exploitation of false data and therefore to significant impacts on the performance and management of the company.

### Performance issues
Good data quality improves the accuracy of analytical applications, leading to better decisions and improving internal procedures to give organizations a competitive advantage.

### Financial issues

Maintaining a certain level of data quality allows organizations to spend less on identifying and correcting their own data.

### Strategic issues

Data quality as a fundamental element of the information management strategy: errors in data can lead to lost business opportunities or suffer from an image deficit

## DATA QUALITY, A LEVER OF COMPETITIVENESS

Data quality becomes an imperative for competitiveness insofar as non-quality generates costs since it refers to the inability to meet the expectations of businesses, consumers or users. The direct financial cost is the most obvious cost of non-quality: any company with commitments to its customers bears this type of cost if it does not meet customer expectations.

Other costs less obvious to identify are however very real, in particular the social costs induced by the overload of work within the teams following the non-quality of a process or of an IT processing, or even unproductive investments when the work carried out by the company does not result in turnover.

Non-quality also generates complaints from customers since the company is unable to guarantee the expected level of quality. Incorrect data therefore causes problems in the processes which impact on customer satisfaction and consequently on the company itself. This insufficiency also affects the company's relations with its partners.

The non-quality also influences the image of the company which generates many impacts on the customers: a downward pressure on the prices by the customer, a need to make commercial gestures or even the loss outright. client.

## LES CRITÈRES DE LA DATA QUALITY

Data Quality refers to the ability of the intrinsic characteristics of data to meet internal (management, decision-making) and external (regulations) requirements of the organization.

These criteria are numerous and must in any case be put into perspective of the use and exploitation which is made of them. For example, during a promotional operation for a customer on his birthday, it will be essential to know his exact date of birth while his age range is sufficient to conduct a marketing study or a paneling. Thus, the quality of the data is relative to its use. The ability of the information system to establish metadata to manage a level of precision will allow users to better suit their needs.

Intrinsic quality criteria

### Uniqueness
This is certainly the most important quality criterion. It guarantees that the data cannot be confused and that it responds to a unique identifier. Are there duplicates in my databases?

The typical example is that of customer databases for which there would be the same Mr Durand in different IT tools of the IS. If our client is not duplicated, errors in addressing or valuing loyalty for the retail sector can be detrimental in the management of the relationship with the company.

Several solutions exist and in particular the implementation of simple reconciliation methods on precise and discriminating fields (same name, first name, address, telephone number), or even so-called “probabilistic” methods based on algorithms using the first method but also the compatible frequencies and approximations. We speak in this case of vague reconciliation often associated with the concept of scoring of confidence.

### Completeness
For this criterion, we will ensure the presence of significant data at the level of the object itself or a more specific attribute.

If we take our customer example and particularly in the case of a business customer, we will ensure that the customer file includes the completeness of Siret which will constitute a strong identification key and also meet regulatory requirements such as the obligation of this information on an invoice.

### Accuracy
This criterion can be split into 2 sub-criteria: precision and validity.

In the context of an address, the postal code must be precise and correspond to the reality of the postal reference data. 44000 corresponds to the postal code of the city of Nantes.
In addition, the validity criterion must also be able to be checked and with regard to postal codes the recent merger of municipalities has changed the reference data of La Poste making certain data in the postal code / municipality pair obsolete.

### Conformity
Compliance is a subset of accuracy and illustrates the data's compliance with regulatory constraints or at least an internal convention. Compliance checks allow for the first quality checks to eliminate inaccurate values. Be careful, however, that compliance with an internal agreement does not always guarantee accuracy.

### Coherence
This criterion represents the absence of conflicting information. In the case of a product benchmark, an inconsistency will be noted when the actual selling price of a product is greater than its maximum authorized selling price. It will also be possible to check the consistency between different instances of the information system and in particular during desynchronization of IS data. In this case, it will suffice to implement synchronization mechanisms by propagating the master data to the application bricks consuming the data. See our article on data governance [LB1].

### Integrity
Integrity represents the links / relationships that a data or an object must necessarily have to be exploitable. The typical example is that of an invoice that is not linked to the corresponding order. We sometimes talk about an "orphan" object. Repository management tools now make it possible to identify these integrity problems by allowing the data steward to recreate the missing links.
The intrinsic data quality criteria can also be supplemented by service criteria. These more subjective elements in their assessment are nevertheless capital for the good use of the data in the IS.

### The freshness
This quality criterion is the relationship between data and time. Obsolescence reflects the fact that a piece of data may have been accurate at a time t but is no longer so as a result of a change in the real world. As part of a customer repository, moving contributes to the obsolescence of addresses each year statistically. These events outside the direct control of data players highlight the need to update data often enough with rapid availability of this update to users who are particularly sensitive to it, in particular to meet transactional or decision-making constraints.

### Accessibility
Accessibility is about the ease of access to data. On the one hand, it is necessary to know where the information really is and what is the point of truth of the data within the IS. On the other hand, this accessibility must be adapted according to the volume of the databases and the use made of the data by the calibration of an event mode (at each update), of a request (at the user's request) or in batch mode for mass synchronizations.

### Relevance
This is the criterion favored by business teams. Data is of quality only if it is relevant, that is to say useful. Data that is too detailed can be useless by the processes or application bricks that consume it. In order to be relevant, the data must be adapted and in line with its use.

### Understandability
The data must indeed be understandable for each user. This pre-criterion assumes alignment in the meaning of the attribute or object. In order to achieve this level of shared understanding, it is recommended that the business universes, concepts and terms be documented by the existence of a business glossary, a data dictionary, an inventory of processing and uses of this data.

In order to improve the quality of data, many tools exist, in particular those proposing the development of Data Catalog.

## DATA QUALITY TOOLS
To cover a data quality improvement process, a certain number of functionalities must be present natively in the Data Quality tools and in particular:

### Profiling
It consists of determining the criteria and objectives of data quality in order to identify areas for improvement and the scope of actions.

### Monitoring
This is the analysis of quality by implementing profiling

### Standardization
It is about having conventions in order to have an adequate representation of the data for all the attributes.

### Cleaning
This is the step of correcting the erroneous data. This cleaning is most of the time automated, however, a strong contribution from users is recommended at least in the validation and arbitration of conflicting data.

### Matching
It refers to the search for records relating to the same entity in order to detect duplicates and avoid inconsistencies between databases.

### Enrichment
This functionality uses external sources or the application of rules aimed at data completeness. Enrichment via API calls to opendata sources (Siren API for recovery of Siret from companies) is a typical example.

### The surveillance
The control makes it possible to follow the evolution of the data over time and to determine their possible deterioration. This step identifies trends in data quality and alerts on defined rule violations by immediately reacting to issues before quality deteriorates.

The data quality processing tools are multiple and vary according to the scope or specificities of the data supported. The Gartner Magic Quadrant annually positions the various publishers and their solutions in this fast-growing market by classifying them as niche players, challengers, visionaries and even leaders.

## DATA QUALITY IN CONCLUSION
Improving the quality of company data requires the implementation of a continuous and comprehensive initiative. The culmination of a data quality approach can be found in the establishment of real data governance or Data Governance. (To see our article on Data Governance, click here)

Good data quality management is essential for creating value for the company. This is a business problem, not just IT: the more it is incorporated into habits, the more the quality approach will progress. Raising awareness as well as training users and operational staff are key areas in the success and improvement of data quality.







































