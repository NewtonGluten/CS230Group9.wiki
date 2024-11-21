# A - Company Name
MyDay
# B - Long-Term Vision Statement:
## Goals: 
The goal at MyDay is to revolutionize health management by providing individuals with direct, real-time monitoring of their vital signs through Samsung wearable devices and smartphones. The platform empowers users with personalized health advice, medication reminders, and alerts for abnormal readings. MyDay is committed to collaborating with Samsung to ensure seamless integration of data from wearable devices, offering users and healthcare providers accurate, real-time health information. This partnership enhances decision-making and chronic condition management through innovative technology, while maintaining the highest standards of data privacy, ethical safeguards, and bias mitigation. Through these efforts, MyDay aims to transform healthcare and provide users with reliable, data-driven solutions for proactive health management.

## Idea Origination:
The idea for MyDay came about during class discussions, where it was observed that users with different brands of smartwatches experienced inconsistencies in health tracking features. While the underlying data, such as heart rate and blood pressure, was similar across devices, the interpretation and presentation of this data varied significantly between manufacturers. MyDay aims to address this issue by creating a unified platform that standardizes health data across various devices, providing consistent, accurate, and easily interpretable advice, regardless of the brand of wearable technology used.

## Purpose/Values/Mission:
MyDay’s mission is to make health management more accessible, proactive, and efficient. The company values privacy, inclusivity, and ethical responsibility in the design of its AI algorithms, ensuring that health data is handled securely while delivering equitable insights across diverse user demographics.


## Key Questions:
1. How can MyDay leverage technology to make healthcare more personalized and accessible?
2. What steps can MyDay take to protect users’ health data while still offering personalized insights?


# C - Strategy and Ethical Impacts AND Ethical Safegaurds

## C.1 : OKRs
OKR 1: Achieve 95% user satisfaction regarding data privacy and security

The app will ensure that the user data is secure and user privacy is preserved. Because the app will have personal sensitive health data, it is imperative that the app data be encrypted at all stages of customer data going from app to server. The app data will be encrypted using asymmetric encryption so that it is end to end encrypted. Also any website portals that are incorporated such as a doctor viewing the personal information will be using ssh to connect to our server. If these steps are not followed correctly it could lead to personal health and doctor information being leaked onto the internet. This is why constant security audits will be enforced on every facet of our app. In order to reach the 95% user satisfaction regarding data privacy and security, numerous surveys will be given to users to poll how they feel about these issues.

OKR 2: Achieve 90% accuracy in health trend predictions by the end of the first year, ensuring reliable monitoring of heart rate, blood pressure, and oxygen levels

Achieving 90% accuracy in health trend predictions by the end of the first year requires developing a reliable machine learning model trained on a diverse dataset. The dataset must include individuals of various ages, genders, ethnicities, and health conditions to ensure the algorithm performs accurately across different groups. Collaboration with healthcare professionals and researchers is essential to refine the system and validate its predictions against medical standards. Regular updates based on user feedback and data from Samsung devices will enhance prediction reliability. Rigorous testing and quality control will ensure the system meets the accuracy goal while adhering to ethical guidelines


OKR 3: Achieve a 75% user retention rate within the first 12 months.

HealthGuard AI aims to achieve a 75% user retention rate by delivering consistent value through real-time health monitoring and actionable feedback, such as alerts for abnormal readings, which create immediate benefits and emotional connections with users. Personalized reminders encourage routine engagement, fostering habit formation and making the app an integral part of users' daily wellness routines.

The app prioritizes accessibility by adhering to WCAG 2.1 standards and offering multilingual support, ensuring inclusivity for diverse users. Trust is built through stringent data privacy measures, including GDPR and HIPAA compliance, and transparent consent processes. Continuous improvement, driven by user feedback, collaborations with healthcare professionals, and system optimizations, ensures the platform evolves to meet user needs. These strategies combine to position HealthGuard AI as a trusted, daily health companion, supporting its retention goal.

OKR 4: Achieve 95% satisfaction rate in accessibility features for disabled patients within 18 months after launch.

MyDay will achieve a 95% satisfaction rate in accessibility features for patients who have any kind of impairments within the first 18 months of launch. In order for MyDay to expand on accessibility and inclusivity, the app would need to provide the necessary options/settings needed to help those who struggle with hearing, vision, and those who are not the most tech-savvy or have trouble with technology. For the stakeholders, they would include the patients, Samsung providing the framework for the app, and doctors in receiving/providing medical decisions/advice. MyDay will be used on Samsung devices like their smartwatches by making use of the sensors of the Galaxy Watch and actively monitoring, collecting data on the user’s vitals. 


## C.2 Metrics: 
* OKR 1: User surveys in regards to security and privacy will be collected as well as third party audits every few months to ensure that data is protected and secure

* OKR 2: Success will be measured by checking how well the system's health predictions match up with user-reported outcomes and feedback from healthcare providers. Surveys and app-based questionnaires will be used to gather user input on how accurate the predictions are in their daily lives. Healthcare providers, who can access shared user data, will give important feedback to confirm the system’s reliability from a clinical perspective. Success will also be reviewed across different groups, like varying ages, genders, ethnicities, and health conditions, to make sure the system works well for everyone. This process will help pinpoint areas to improve and make sure the predictions are reliable and fair.


* OKR 3: The success will be measured by tracking the number of users who continue to actively use the app after the first year. The percentage will be calculated based on the total number of users at the start versus those who remain active 12 months later. Surveys and user activity metrics will be analyzed to understand why users stay or leave.

* OKR 4: Success will be measured through a feedback survey across several demographics regarding usage and satisfaction. Feedback survey will consist of questions and user input regarding accessibility features within MyDay. Users will be asked about overall satisfaction, ease of use, navigation, customization, implementation, and effectiveness with each aspect being rated from very dissatisfied to very satisfied. Users will also be given an option to elaborate more on accessibility such as what has caused difficulty, where improvements can be made, and their experience overall. User surveys will be reviewed and compiled, where we will be able to determine where exactly regarding accessibility needs to be improved as well as revised.

## C.3 Ethical Inpact(s)/Issue(s): 
* OKR 1: Data breach risks: There are concerns with personal information being potentially released in the event of a breach of data. This could have dire consequences for customers and doctors alike. Users are trusting the MyDay platform to keep them safe and secure with their data

| Stakeholder | Financial | Privacy | Conflicting Interest | Violation of Rights
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Users  | Low  | High  | Mid  | Mid  
| Doctors   | Low | Mid  | Mid  | Low 
| MyDay | High  | Low | Mid  | Low 
| Samsung        | Mid     | Low | High  | Low 

User/Customer Stakeholder: The financial risk for customers using the MyDay app is very low due to the information that is gathered through the MyDay app has little to no financial repercussions on their own. This is however not the case when it comes to the privacy risks that users could face. User’s personal health data is going to be on our app and servers. Even with the most thorough and concrete security practices, there is always a potential risk or vulnerability that could exist. This would lead to HIPAA violations which are set up to protect patients' health information. The conflicting interest risk is rather low for users as they are incentivised to use the app as it can give them insights on their health that they otherwise might not have. Lastly the users have a risk having a violation of their rights happen due to the potential data leaks. This has happened before with the [1] Anthem health care provider not having properly protected patient’s data. This breach caused patients [1] social security numbers to be leaked along with their health history which violated HIPAA.

Doctors Stakeholder: Doctors have a very low financial risk when using the MyDay app as they are not required to own a Samsung smartwatch and can simply access the MyDay information remotely. Doctors have a mid level of risk in terms of privacy as it is not their health information that is being recorded but the times they access the data is. If a data leak were to happen then it would be known what patients of the doctor were being seen by them. There is a small amount of conflicting interests for doctors as by using our data it would lead them to potentially favor our data over other data. This has inherent risk as it could form a bias towards one set of data versus another and could lead to inaccurate diagnosis. Doctors using MyDay do not have an increased risk of having their rights violated when compared with not using MyDay. The main point of concern is rather with doctors violating patients rights.

MyDay(Company) Stakeholder: The MyDay company shoulders most of the financial risk with the app as the company would be paying for the servers and app infrastructure. If anything were to go wrong such as a data breach in the case of Anthem where they had to pay [1] $115 million to the affected parties of the breach, it would cripple and potentially bankrupt the company. The company itself does not have any significant privacy risks as it is mainly user data that is being collected. The only possible way I can think of the company or employees' privacy being at risk is if there is employee data in the code or comments. For the company's conflicting risk, it is low due to the company and employees being directly benefited from the app doing well. Thus this would create a positive reinforcement to continue to improve the app and its security. The company has little exposure to its rights being violated due to the nature of the company being user/patient focused.

Samsung Stakeholder: Samsung has a degree of financial risk because of MyDay due to the potential fallout of a bad public relation issue with MyDay. Samsung does not have any capital at risk directly but more of Samsung customers are going elsewhere because of a potential scandal with MyDay. Samsung has very little privacy risk as MyDay is gathering the data that Samsung provides through their smartwatches and therefore Samsung can directly control what gets shared. Samsung has a high degree of conflicting interest as they could be incentivised to create their own MyDay like app and muscle MyDay out of its position. A close relationship between MyDay and Samsung has to exist for this to work. Samsung has probably the lowest risk of their rights getting violated as they are simply a technological tool in this scenario.

* OKR 2: Bias in Health Recommendations: If the AI system used by MyDay is trained on a non-representative dataset, certain demographics could receive inaccurate or less effective health insights.

| Stakeholders  | Financial Risk | Privacy Risk  | Conflict Interest Risk | Violation of Rights
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Users  | Low  | High  | Low  | High
| Healthcare Providers  | Low | Mid  | Mid  | Mid
| MyDay | Mid | High  | Mid  | High
| Third Party Data Processors  | Mid  | High  | High  | Mid
| Samsung        | Mid     | High        | Mid            | High

Users: Users face a high privacy risk, as sensitive health data collected from Samsung wearables could be exposed or misused in a breach. The financial risk is lower but can increase in cases of identity theft or fraud. Violations of users' rights are significant if personal health information is mishandled without consent.

Healthcare Providers: Moderate privacy and conflicting interest risks exist for healthcare providers, as they may receive inaccurate data or recommendations that conflict with clinical guidelines, resulting in potential harm to patient care.

MyDay: MyDay carries significant financial and privacy risks due to the possibility of data breaches and lawsuits. If the AI system is biased, it could create conflicts of interest, as the company may prioritize business growth over user privacy and data integrity, further exposing itself to legal liabilities.

Third Party Data Processors: Third-party data processors, responsible for managing and securing user data on behalf of MyDay, face high privacy risks if they fail to implement adequate security measures, resulting in data breaches. Financial risks are moderate, as they may be subject to penalties or litigation if they fail to protect data. Conflicting interest risks are high, as third-party processors may prioritize efficiency and cost-saving over comprehensive security practices. Violations of rights are moderate, as poor data protection could indirectly result in users’ rights being violated.

Samsung: As the supplier of the devices that gather health data, Samsung faces substantial privacy and financial risks if their devices are implicated in a data breach. Conflicting interest risks are moderate, as they must balance their business relationship with MyDay and ensure that user data is handled responsibly. If violations occur, Samsung may also face lawsuits and a loss of consumer trust, like other cases involving breaches of personal data.


* OKR 3: Over-reliance on AI and Data Privacy: A high retention rate may indicate users are overly dependent on AI for health decisions, potentially neglecting professional medical advice. This increases the risk of AI misinterpretation in critical situations. Additionally, prolonged data collection raises the risk of privacy breaches, which could expose sensitive health information and cause significant harm.


| Stakeholder           | Financial | Privacy | Conflicting Interest | Violation of Rights |
|------------------------|-----------|---------|-----------------------|---------------------|
| Users                 | Low       | High    | Low                   | Mid                 |
| Healthcare Providers  | Low       | Low     | Low                   | None                |
| AI Developers         | Mid       | Low     | Low                   | None                |
| Governments/Regulators| None      | None    | Mid                   | None                |
| Customer Support Teams| None      | Mid     | Low                   | None                |

The ethical risks associated with each stakeholder in the HealthGuard AI project vary in scope and severity. For users, financial risks are considered low, as the cost of using the app is minimal compared to its benefits, such as reduced reliance on in-person medical consultations. However, privacy risks are high because users' sensitive health data is stored and processed. Any breaches or misuse of this data could lead to significant consequences, such as identity theft or discrimination. While the risk of conflicting interests is low since users directly benefit from the app, there is a moderate risk of rights violations if their consent is mishandled or if data-sharing policies are unclear.

Healthcare providers face relatively low risks overall. Financial risks are minimal because they primarily use the app's data to inform care rather than bearing development costs. Privacy risks are also low, as healthcare providers typically operate under strict data protection regulations and professional standards. Conflicts of interest are unlikely since the app is designed to support their work rather than replace it. Similarly, there is no significant risk of their rights being violated through their engagement with the platform.

AI developers experience moderate financial risks due to the substantial investments required for research, development, and compliance with regulatory standards. Their exposure to privacy risks is low, as robust encryption and adherence to privacy laws such as GDPR reduce the chances of breaches. The potential for conflicting interests is minimal, as developers' primary objective is to optimize the app's functionality. Furthermore, their rights are not at risk as their role involves technological development rather than data management or user interaction.

For governments and regulators, financial risks are non-existent since they do not directly invest in the system. Privacy risks are also negligible, as these stakeholders oversee regulations rather than handle data themselves. However, they face a moderate risk of conflicting interests as they must balance fostering innovation with enforcing ethical and legal compliance. There is no apparent risk of rights violations for government entities or regulators.

Customer support teams face no financial risks as their role is operational rather than strategic. They do, however, face moderate privacy risks because they may interact with sensitive user data while assisting with queries. This risk underscores the need for strict adherence to data protection protocols. The potential for conflicting interests is low, as their primary function is to ensure user satisfaction and resolve issues. Like healthcare providers, there is no significant risk of their rights being compromised.

These risks align with broader concerns in the health-tech sector. High-profile incidents, such as the Strava heatmap data breach, highlight the importance of stringent data security measures. Additionally, the ethical issue of users over-relying on AI in healthcare settings has been widely studied, with many researchers emphasizing the need for human oversight to ensure safe and effective outcomes. Accessibility also poses a significant challenge, as technologies that fail to consider diverse user needs may inadvertently marginalize groups such as the elderly or disabled. To address these risks, HealthGuard AI has implemented safeguards like end-to-end encryption, GDPR compliance, and user-centered design principles, which help mitigate potential ethical and operational challenges.

OKR 4: Exclusion of Patients with Disabilities: If MyDay were to have a poor implementation or lack of accessibility features, some demographics or individuals may experience discrimination/exclusion due to unequal access/experience.

| Stakeholders  | Financial Risk | Privacy Risk  | Conflict Interest Risk |
| ------------- | ------------- | ------------- | ------------- |
| Patient/User  | None  | High  | Medium  |
| Company  | High  | High  | High  |
| Samsung  | Medium  | Medium  | Medium  |
| Doctors  | Low  | Medium  | High  |

Patient/User: For patients, there will be no risks financially as there will be no connections or correlations. For privacy risks, the lack of features or poor implementations for accessibility can greatly affect their trust in the company, which can involve discrimination and affect the company financially. The main concern when it comes to privacy risk and the patient's trust. If accessibility features were to be poorly implemented into the app or not have the necessary features to satisfy those with either hearing, vision, or speech impairment, it would result in the patient losing trust in the company and potentially also lead to discrimination. One real-life example of lack of accessibility and discrimination would be National Federation of the Blind (NFB) vs. HRB Digital LLC and HRB Tax Group, inc.[1] The NFB accuses of H&R Block of discriminating against those with disabilities from having an equal experience on their website. The consent decree would state in the document, “...contains barriers that prevent full and equal use by blind persons, in violation of Title III of the ADA…”. The lack of trust in the company and exclusion of these features can greatly affect the company regarding reputation. For the conflict interest risk, the conflict interest risk is medium. Patients with disabilities will want accessibility features to allow them to fully navigate and make use of the entire app. In order for trust to be maintained between the patients and the company, putting a priority in creating accessibility features that is fully thought out for every patient is important. 

Company: For the company, financial risk would be high due to the possible result of lack of accessibility issues being the loss of trust and discrimination, which can also lead to legal actions. For privacy, privacy risk would be high, lack of or poor implementation of accessibility features can result in sensitive data possibly being exposed, being vulnerable to any data breach and risking the trust with their patients. As for conflict interest risk, it would be put at high. For the company, the trust between them and the patients is extremely important. For trust to be maintained and transparent between both stakeholders, creating an app with accessibility features that is carefully designed in guaranteeing equal access to those with disabilities is important with ensuring trust between the patients and company.

Samsung: For Samsung, financial risk would be medium. For Samsung to provide the software and device needed to operate can also be at risk regarding their reputation and increased cost in making improvements on accessibility features. For privacy, privacy risk is at medium, hosting an app that has a poorly designed implementation of accessibility can also put their reputation at risk if security standards are not met and also contribute to trust issues with the patients. As for conflict interest risk, it would be medium, creating an app that is up to security standards would be crucial to ensure features can be used reliably without any risk of vulnerability regarding personal information.

Doctors: For doctors, financial risk would be low, the only issue that can affect doctors financially would be the misuse of the patient’s data or information, possibly affecting income and trust between their patients. For privacy risk, it would be medium, in any case their patient’s personal information and records were to be exposed or vulnerable to attacks, doctors would be affected by this, resulting in legal actions and their credibility/practices being at risk as well. For conflict interest risk, it would be high, doctors will want to have an app that patients can fully navigate through and be able to provide them recorded data for them to confidently analyze and provide the necessary advice/care.

## C.4 Ethical Safeguards: 
* OKR 1: Data breach security: Implementing differential privacy in MyDay databases which will make any data breach to be much less effective. Also introducing mandatory security audits on regular intervals will help prevent an attack from happening in the first place A way to employ a safeguard for user data and privacy is to employ a tactic know as differential privacy. This involves adding meaningless data to users records to conceal the real data. [13] Differential privacy makes data leaks much less meaningful as the added data would cause attackers to be unable to decipher between the real data and the fake inserted data. It is important to note that the random data that is added has to also be added in a random way as having a systematic way of applying data would lead to a clue for attackers. To ensure that we are implementing differential privacy correctly we will be employing third party security companies and white hat hackers. These parties will do routine security checks on our systems and give us clear data on how we are doing. It is rather difficult to concretely assess how effective we are doing as we are only as sure as the tests that we implement. This means we will need to constantly consult third parties on our security tactics.

OKR 2: Bias Mitigation: MyDay’s data scientists and AI engineers, along with academic researchers who specialize in algorithmic fairness and bias, will handle the collection and improvement of diverse datasets for training the AI. Samsung’s data analytics team will help by making sure the information collected from wearable devices includes a wide range of people, covering different ages, genders, races, incomes, and health conditions. Healthcare professionals will also be involved to ensure the data matches real-world medical standards and provides accurate health insights. Ethical oversight committees will keep an eye on the process to make sure everything follows privacy laws like GDPR and HIPAA. The datasets will be reviewed and updated regularly to ensure fairness and accuracy as more users join the platform.

Real-World Reference: Amazon’s Rekognition AI Bias (2019) case, where their facial recognition software demonstrated significant bias against women and people of color, underscores the importance of training AI on diverse datasets to prevent discrimination [11].



* OKR 3: Safeguards for AI Reliance and Data Privacy: MyDay will prompt users to consult healthcare professionals for serious health concerns, emphasizing that AI is a supplementary tool. To protect user data, MyDay will implement encryption, secure cloud storage, and regular audits to ensure GDPR and HIPAA compliance, while allowing users full control over their data.

OKR 4: In order for MyDay to mitigate or reduce the issue with the exclusion of patients with disabilities from poorly implemented or lack of accessibility features with the goal to maintain a 95% satisfaction rate in accessibility, our solution would be to conduct accessibility audits to ensure the app and accessibility features are up to standards in providing access to everyone including patients of varying disabilities. With the goal of a 95% satisfaction rate, an audit would be needed to fully ensure and minimize the issue of people with disabilities from being excluded from using the app. For this solution, we will conduct audits on the app and ensure they meet the standards and guidelines of the WCAG 2 [2], along with hiring professionals for manual checking such as professionals from “AudioEye” [3]. An audit would be performed every 4 to 6 months and will be thoroughly examined through numerous human testing to detect the effectiveness of each feature whether it meets expectations from the patient or needs to be improved on. Human testing would be testing live captions, sign language, volume control, contrast, color customization, and many more on the WCAG 2 requirements. Another method of testing accessibility and the app’s effectiveness is collecting feedback from disabled groups on how accessible and effective the existing accessibility settings are when using the app.


