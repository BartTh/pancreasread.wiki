Relevance of pancreatic imaging
=====

The close parallel between disease incidence and mortality highlights the poor prognosis associated with pancreatic cancer `1`. The prevalence was 2098 in 2017 and 5-year survival in the Netherlands remains as low as 9\% in patients with pancreatic cancer `2`. Worldwide the incidence ranges from 1 to 10 cases per 100,000 people for all types of pancreatic cancer, 85\% of which are adenocarcinomas `3`. The late stage at which patients are diagnosed is perhaps the most important factor underlying the low survival rate. Development of the disease is often asymptomatic until development into an advanced stage, of which 20\% is feasible for initial resection `4`. Potentially curative resection often leads to recurrence `1`. Poor chemo- and radiotherapy response, early recurrence and metastasis is supported by the tumor biology of pancreatic cancer. Distant metastases complicate 90\% of pancreatic cancer cases according to autopsy series `5`. Family history of pancreatic cancer `6`, a personal history of smoking `7`, chronic pancreatitis `8` and diabetes mellitus `9, 10` have been identified as risk factors for pancreatic cancer.

Deep learning
-----

The popularity of machine learning in medical imaging has grown in the past years, mostly due to hardware improvements, allowing for faster training of a convolutional neural network (CNN). But also due to data availability. 
Employing CNNs in the processing of volumetric data has taken a lot of effort, 2D CNNs have been used to aggregate 3D features in adjacent slices `12` \cite{chen2015automatic}, multi-view planes `13` \cite{setio2016pulmonary} or orthogonal planes `14` \cite{prasoon2013deep}. However, none of these methods make full use of the 3D spatial information effectively `15` \cite{yu2017volumetric}. Thus, multiple studies started employing 3D CNNs to cope `16, 17` \cite{cciccek20163d,merkow2016dense} with segmentation problems in medical volumetric data based on the design principles of U-Net `18` \cite{ronneberger2015u}.

Goal
-----

The intention of this project was to make implementation of deep learning algorithms more feasible in the general clinic. It was thus not about performance and evaluation of a certain algorithm but about creating an environment that allows for exploration of possibilities. With this in mind it was important that the application has an interchangeable algorithm, and can be changed easily for different purposes. This is a Flask based application where the deep learning prediction algorithm is run in linux, emphasizing application modularity. This web application has a basic uploading interface (/), a processing page (/stream) and an image review page (/view). The application is based on HTML5 and Javascript to prevent necessity of external software allowing for direct usage in the a browser controlled by the clinician.

The following files are presented for this purpose:
- [hello.py](https://github.com/BartTh/pancreasread/blob/master/hello.py) &mdash; Main file processing and managing data
- [User manual](https://github.com/BartTh/pancreasread/wiki/User-manual) &mdash; How to use this tool as a clinician
- [Developer manual](https://github.com/BartTh/pancreasread/wiki/Developer-manual) &mdash; How to use and set up a VM to run this application on the google cloud platform on a novel instance

Discussion
-----
This project focused on construction of an application that would bring deep learning one step closer to the clinic. The result is a simple web interface which allows usage on the native clients in a hospital. Pre processing of the data solely requires Matlab, which is available in the hospital software environment. With automatic segmentation of the pancreas volume as an example and proof of concept, a lot of work remains before it can be clinically implemented.

Recommendations for clinical implementation are multi fold. The algorithm that processes the uploaded scan directly determines efficiency and acceptance of this tool. Thus replacement of the current CUMED network can greatly enhance clinical acceptability. Furthermore, user experience can be improved by allowing the user to upload multiple files at the same time instance. When the DICOM files have been anonymized sufficiently, one could this about uploading the DICOM files directly, taking away the burden of conversion on the local client.

References
-----

[1] Rebecca Siegel, Jiemin Ma, Zhaohui Zou, and Ahmedin Jemal. Cancer statistics, 2014.
CA: a cancer journal for clinicians, 64(1):9–29, 2014.
[2] Nederlandse Kankerregistratie beheerd door IKNL 
c March 2018.
[3] David P Ryan, Theodore S Hong, and Nabeel Bardeesy. Pancreatic adenocarcinoma.
New England Journal of Medicine, 371(11):1039–1049, 2014.
[4] Sonja Gillen, Tibor Schuster, Christian Meyer Zum Büschenfelde, Helmut Friess, and
Jörg Kleeff. Preoperative/neoadjuvant therapy in pancreatic cancer: a systematic
review and meta-analysis of response and resection percentages. PLoS medicine,
7(4):e1000267, 2010.
[5] Terumi Kamisawa, Tomoaki Isawa, Morio Koike, Kouji Tsuruta, and Atsutake
Okamoto. Hematogenous metastases of pancreatic ductal carcinoma. Pancreas,
11(4):345–349, 1995.
[6] Ralph H Hruban, Marcia Canto, Michael Goggins, Richard Schulick, and Alison P
Klein. Update on familial pancreatic cancer. Advances in surgery, 44:293, 2010.
[7] Simona Iodice, Sara Gandini, Patrick Maisonneuve, and Albert B Lowenfels. Tobacco
and the risk of pancreatic cancer: a review and meta-analysis. Langenbeck’s archives of
surgery, 393(4):535–545, 2008.
[8] Sara Raimondi, Albert B Lowenfels, Antonio M Morselli-Labate, Patrick Maisonneuve,
and Raffaele Pezzilli. Pancreatic cancer in chronic pancreatitis; aetiology, incidence, and
early detection. Best practice & research Clinical gastroenterology, 24(3):349–358, 2010.
[9] C Bosetti, V Rosato, D Li, D Silverman, Gloria M Petersen, PM Bracci, RE Neale, J Muscat,
K Anderson, S Gallinger, et al. Diabetes, antidiabetic medications, and pancreatic
cancer risk: an analysis from the international pancreatic cancer case-control consortium.
Annals of oncology, 25(10):2065–2072, 2014.
[10] Raghuwansh P Sah, Sajan Jiv Singh Nagpal, Debabrata Mukhopadhyay, and Suresh T
Chari. New insights into pancreatic cancer-induced paraneoplastic diabetes. Nature
Reviews Gastroenterology and Hepatology, 10(7):423, 2013.
