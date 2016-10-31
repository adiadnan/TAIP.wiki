# # **Requirment Analysis **

Given an image and a description of a house, the goal is to be able to:

Interpret the text in the description and extract relevant information that would interest a potential buyer (ex: the house has 2 bedrooms)  by means of natural language processing (NLP). 

Complete the information given by the description with information extracted from the picture, using digital image processing algorithms for object recognition. Therefore, the program must be able to discover relevant data such us how many floors does the house have, does it have a yard or not, how many swimming pools does it have etc). The purpose is to bring out new information regarding the house, ignoring what we already know from the description. 

# Computer vision 

Computer vision is an interdisciplinary field that deals with how computers can be made to gain high-level understanding from digital images or videos. From the perspective of engineering, it seeks to automate tasks that the human visual system can do

# Recognition

The classical problem in computer vision, image processing, and machine vision is that of determining whether or not the image data contains some specific object, feature, or activity. Different varieties of the recognition problem are described in the literature:

**Object recognition** (also called object classification) – one or several pre-specified or learned objects or object classes can be recognized, usually together with their 2D positions in the image or 3D poses in the scene. Blippar, Google Goggles and LikeThat provide stand-alone programs that illustrate this functionality.

**Identification** – an individual instance of an object is recognized. Examples include identification of a specific person's face or fingerprint, identification of handwritten digits, or identification of a specific vehicle.

**Detection**– the image data are scanned for a specific condition. Examples include detection of possible abnormal cells or tissues in medical images or detection of a vehicle in an automatic road toll system. Detection based on relatively simple and fast computations is sometimes used for finding smaller regions of interesting image data which can be further analyzed by more computationally demanding techniques to produce a correct interpretation.

### Several specialized tasks based on recognition exist, such as:

**Content-based image retrieval** – finding all images in a larger set of images which have a specific content. The content can be specified in different ways, for example in terms of similarity relative a target image (give me all images similar to image X), or in terms of high-level search criteria given as text input (give me all images which contains many houses, are taken during winter, and have no cars in them).

**Pose estimation** – estimating the position or orientation of a specific object relative to the camera. An example application for this technique would be assisting a robot arm in retrieving objects from a conveyor belt in an assembly line situation or picking parts from a bin.

**Optical character recognition (OCR)** – identifying characters in images of printed or handwritten text, usually with a view to encoding the text in a format more amenable to editing or indexing (e.g. ASCII).

**2D Code reading Reading** of 2D codes such as data matrix and QR codes.

**Facial recognition**

**Shape Recognition Technology (SRT)** in people counter systems differentiating human beings (head and shoulder patterns) from objects

# Important names in the field, research teams

1. Thoth 

Thoth is motivated by today's context in which the quantity of digital images and videos available on-line continues to grow at a phenomenal speed. The main objectives of the team are: designing and learning structured models capable of representing this visual information; learning visual models from minimal supervision or unstructured meta-data; and large-scale learning and optimization. An additional focus of Thoth is on collection of appropriate datasets and design of accompanying evaluation protocols.


Researchers:
 * Karteek Alahari 
 * Zaid Harchaoui 
 * Julien Mairal 
 * Gregory Rogez 
 * Cordelia Schmid (Head) 
 * Jakob Verbeek

2. Stanford Vision Lab
Research in our lab focuses on two intimately connected branches of vision research: computer vision and human vision. In both fields, we are intrigued by visual functionalities that give rise to semantically meaningful interpretations of the visual world.

Researchers
 * Fei-Fei Li, Ph.D.
 * Juan Carlos Niebles, Ph.D.

# Related Articles and books
1.  "Word co-occurrence model" 
Y Mori; H Takahashi & R Oka (1999). "Image-to-word transformation based on dividing and vector quantizing images with words.". Proceedings of the International Workshop on Multimedia Intelligent Storage and Retrieval Management.
2.  "Annotation as machine translation" 
P Duygulu; K Barnard; N de Fretias & D Forsyth (2002). "Object recognition as machine translation: Learning a lexicon for a fixed image vocabulary". Proceedings of the European Conference on Computer Vision. pp. 97–112. Archived from the original on 2005-03-05.
3. "Statistical models" 
J Li & J Z Wang (2006). "Real-time Computerized Annotation of Pictures". Proc. ACM Multimedia. pp. 911–920.
J Z Wang & J Li (2002). "Learning-Based Linguistic Indexing of Pictures with 2-D MHMMs". Proc. ACM Multimedia. pp. 436–445.
4. "Automatic linguistic indexing of pictures"
J Li & J Z Wang (2008). "Real-time Computerized Annotation of Pictures". IEEE Trans. on Pattern Analysis and Machine Intelligence.
J Li & J Z Wang (2003). "Automatic Linguistic Indexing of Pictures by a Statistical Modeling Approach". IEEE Trans. on Pattern Analysis and Machine Intelligence. pp. 1075–1088.
5. "Hierarchical Aspect Cluster Model"
K Barnard; D A Forsyth (2001). "Learning the Semantics of Words and Pictures". Proceedings of International Conference on Computer Vision. pp. 408–415. Archived from the original on 2007-09-28.
6. "Latent Dirichlet Allocation model"
D Blei; A Ng & M Jordan (2003). "Latent Dirichlet allocation" (PDF). Journal of Machine Learning Research. pp. 3:993–1022. Archived from the original (PDF) on 2005-05-21.

# Resources and tools available
1. AlchemyAPI Image Tagging API, http://www.programmableweb.com/api/alchemyapi-image-tagging
AlchemyAPI Image Tagging API performs tagging of images on internet-accessible URLs and image files. This API allows extracted meta-data to be returned in XML and JSON formats. Requests are in JSON and responses are in JSON, RDF, or XML. Authentication is through unique and private API Key. AlchemyAPI is a data mining platform. It provides a set of semantic analysis capabilities in the natural language processing field. Customers are able to perform social media monitoring, target advertisements, track sentiment in media, automate content aggregation and recommendation.

2. TagPix - Image tagging tool, https://codecanyon.net/item/tagpix-image-tagging-tool/4900472
With tagPix you can tag images and create realy nice tooltips. It’s pure developed with HTML/CSS/JS and don’t need a Database to work. When you finish with tagging just copy/paste the outputed code. Support all mayor browsers and work also on mobile devices.

3. Imagga API, https://imagga.com/
The Imagga API is a set of image understanding and analysis technologies available as a web service that allows you to automate the process of analyzing, organizing and searching through large collections of unstructured images.

4.Google Cloud Vision, https://cloud.google.com/vision/
Google Cloud Vision API enables developers to understand the content of an image by encapsulating powerful machine learning models in an easy to use REST API. It quickly classifies images into thousands of categories (e.g., "sailboat", "lion", "Eiffel Tower"), detects individual objects and faces within images, and finds and reads printed words contained within images. You can build metadata on your image catalog, moderate offensive content, or enable new marketing scenarios through image sentiment analysis. Analyze images uploaded in the request or integrate with your image storage on Google Cloud Storage.