# Requirement Analysis 

Given an image and a description of a house, the goal is to be able to:

Interpret the text in the description and extract relevant information that would interest a potential buyer (example: the house has 2 bedrooms)  by means of natural language processing (NLP). 

Complete the information given by the description with new information extracted from the picture, using computer vision algorithms such as object recognition. Therefore, the program must be able to discover relevant data that wasn't explicitly mentioned such us how many floors does the house have, does it have a yard or not, how many swimming pools does it have etc. 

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

**2D Code reading** - Reading of 2D codes such as data matrix and QR codes.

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

# Natural Language Processing

  Natural language processing is a field of computer science, artificial intelligence, and computational linguistics concerned with the interactions between computers and human (natural) languages. As such, NLP is related to the area of human–computer interaction. 

  NLP is used to analyze text, allowing machines to understand how human’s speak. This human-computer interaction enables real-world applications like automatic text summarization, sentiment analysis, topic extraction, named entity recognition, parts-of-speech tagging, relationship extraction, stemming, and more. NLP is commonly used for text mining, machine translation, and automated question answering.

  NLP is characterized as a hard problem in computer science. Human language is rarely precise, or plainly spoken. To understand human language is to understand not only the words, but the concepts and how they’re linked together to create meaning. Despite language being one of the easiest things for humans to learn, the ambiguity of language is what makes natural language processing a difficult problem for computers to master.

  Current approaches to NLP are based on machine learning, a type of artificial intelligence that examines and uses patterns in data to improve a program's own understanding. Most of the research being done on natural language processing revolves around search, especially enterprise search.  

  Common NLP tasks in software programs today include:

  - Sentence segmentation, part-of-speech tagging and parsing.
  - Deep analytics.
  - Named entity extraction.
  - Co-reference resolution.


# Important names in the field, research teams

1. The Stanford NLP Group 

The Natural Language Processing Group at Stanford University is a team of faculty, postdocs, programmers and students who work together on algorithms that allow computers to process and understand human languages. Our work ranges from basic research in computational linguistics to key applications in human language technology, and covers areas such as sentence understanding, automatic question answering, machine translation, syntactic parsing and tagging, sentiment analysis, and models of text and visual scenes, as well as applications of natural language processing to the digital humanities and computational social sciences.

A distinguishing feature of the Stanford NLP Group is our effective combination of sophisticated and deep linguistic modeling and data analysis with innovative probabilistic, machine learning, and deep learning approaches to NLP. Our research has resulted in state-of-the-art technology for robust, broad-coverage natural-language processing in a number of languages. We provide a widely used, integrated NLP toolkit, Stanford CoreNLP. Particular technologies include our competition-winning coreference resolution system; a high speed, high performance neural network dependency parser; a state-of-the-art part-of-speech tagger; a competition-winning named entity recognizer; and algorithms for processing Arabic, Chinese, French, German, and Spanish text.

The Stanford NLP Group includes members of both the Linguistics Department and the Computer Science Department, and is part of the Stanford AI Lab.

2.Dr. Richard Bandler

Dr. Richard Bandler is the Co-Founder of the field of Neuro-Linguistic Programming. A distinguished visitor to Menninger's Foundation, a Keynote Speaker for many Associations and Foundations. He has participated at many grand rounds at teaching hospitals. He was an Associate Professor at UCSC and a Graduate Advisor at Colleges. The Society of NLP-Richard Bandler has over 600 Institutes around the world. Dr Bandler is a consultant to many Fortune 500 Companies., the US Military, US Intelligent Agencies, Major League Baseball teams, NFL players and Olympic Athletes. He is a true designer of training programs. He has been the CEO of several corporations from Training and Consulting companies to a Research and Development company specializing in Optics and Holographic Storage systems. Dr. Bandler has continued to improve and evolve the field of NLP and gone on to develop other seminars as well, Design Human Engineering, Persuasion Engineering, Neuro-Hypnotic Repatterning.

3.John Grinder now refers to the original NLP modelling projects as Classic Code NLP; his more recent work is called New Code NLP. John Grinder initiated The New Code originally with Judith Delozier and more recently with Carmen Bostic St Clair. The New Code streamlines and brings significant enhancements to the now thirty year old Classic Code. John and Carmen deliver a full schedule of New Code NLP-based seminars around the world. 

# Related Articles and books
1.  "Foundations of Statistical Natural Language Processing" 
 This book is designed as a thorough introduction to statistical approaches to natural language processing.
 Chris Manning and Hinrich Schütze
2.  "Speech and Language Processing" 
 An Introduction to Natural Language Processing, Computational Linguistics
and Speech Recognition
 Dan Jurafsky and James H. Martin
3. "Building Natural Language Generation Systems (Studies in Natural Language Processing)" 
 This book explains how to build Natural Language Generation (NLG) systems - computer software systems which use techniques from artificial intelligence and computational linguistics to automatically generate understandable texts in English or other human languages, either in isolation or as part of multimedia documents, Web pages, and speech output systems. 
 Ehud Reiter and Robert Dale 

# Resources and tools available
1. Apache OpenNLP: https://opennlp.apache.org/
   - a machine learning toolkit that provides tokenizers, sentence segmentation, part-of-speech tagging, named entity extraction, chunking, parsing, coreference resolution, and more.
2. Natural Language Toolkit (NLTK): http://www.nltk.org/
   - a Python library that provides modules for processing text, classifying, tokenizing, stemming, tagging, parsing, and more.
3. Standford NLP: http://nlp.stanford.edu/
  - a suite of NLP tools that provide part-of-speech tagging, the named entity recognizer, coreference resolutionsystem, sentiment analysis, and more.
4. MALLET: http://mallet.cs.umass.edu/
  - a Java package that provides Latent Dirichlet Allocation, document classification, clustering, topic modeling, information extraction, and more.


