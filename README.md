# Hi, I'm Guru Sai Harsha 👋

**Data Science & AI undergraduate at IIIT Dharwad (B.Tech, 2027)**, focused on deep learning, computer vision and NLP, and on taking models all the way from training to a working app.

🔍 **Currently looking for:** Data Science / ML / AI engineering internships (remote or Hyderabad)  
📫 **Reach me:** gurusaiharsha30@gmail.com · [LinkedIn](https://www.linkedin.com/in/guru-sai-harsha-akula-52151b2a1)

---

## 🚀 Featured Projects

### 🖼️ [AI Image Authenticity Detector](https://github.com/HARSHA211969/Fake-Image-Detector)
Full-stack web app that classifies images as **real or AI-generated**.  
🌐 **[Try the live demo →](https://fake-image-detector-six.vercel.app)**
- Fine-tuned an ImageNet-pretrained **ResNet50** (froze early layers, trained layer3 and layer4) with a custom regularized classifier head (dropout + batch norm), BCE loss, Adam and LR scheduling
- **FastAPI** backend returning the prediction, confidence and class probabilities; **Next.js** frontend with drag-and-drop upload
- Exported the model to **ONNX** for deployment

`PyTorch` `ResNet50` `FastAPI` `Next.js` `ONNX` · Team of 6

### 🔐 [Secure Face Authentication System](https://github.com/HARSHA211969/face__auth_system)
End-to-end face login pipeline with **anti-spoofing** and **privacy-preserving storage**.
- **SCRFD** face detection → **MiniFASNet** liveness (blocks photo and screen attacks) → **MobileFaceNet** recognition embeddings
- Stores only **salted biohash templates**: no raw faces or embeddings are ever saved
- **Gradio** GUI and CLI for enrollment and authentication

`Python` `OpenCV` `ONNX` `Gradio` · Team of 4

### 📚 [Dietary QA System using TF-IDF](https://github.com/HARSHA211969/Dietary-QA-System-using-TF-IDF)
Document-grounded question answering over **~45 diet and nutrition books**.
- Pipeline: PDF text extraction → cleaning → paragraph chunking → **TF-IDF index** → **cosine-similarity** retrieval
- Confidence threshold returns "not available" instead of guessing; every answer cites its source document and score
- Evaluated on a set of 15 test questions

`Node.js` `TF-IDF` `NLP` `Information Retrieval` · Team of 4

### ✈️ [Airline Route Network using Prim's Algorithm](https://github.com/HARSHA211969/Prims-algorithm.-airlines)
Computes the **minimum spanning tree** of an airport route graph loaded from CSV.

`Java` `Graph Algorithms`

---

## 🛠️ Tech Stack

**Languages:** Python · Java · JavaScript  
**ML / DL:** PyTorch · CNNs · Transfer Learning · OpenCV · ONNX · TF-IDF · Jupyter  
**Backend & Tools:** FastAPI · Node.js · Gradio · Git · GitHub

## 🌱 Currently Learning
LLMs, RAG pipelines (LangChain, embeddings, vector search) and on-device model deployment
