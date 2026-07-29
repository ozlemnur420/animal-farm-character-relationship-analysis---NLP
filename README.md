#  Animal Farm Character Relationship Analysis

This project analyzes character interactions in George Orwell's *Animal Farm* using Natural Language Processing (NLP), Large Language Models (LLMs), and graph analysis techniques.

The goal is to automatically identify characters, extract relationships between them, simplify relationship descriptions using an LLM, and visualize the resulting social network as both static and interactive graphs.

---

##  Project Objectives

- Extract character names from the novel using Named Entity Recognition (NER)
- Standardize character names with the help of an LLM
- Detect character co-occurrences using a sliding window approach
- Generate semantic relationship descriptions between character pairs
- Simplify extracted relationships using Gemini LLM
- Construct a character relationship graph
- Perform Degree Centrality analysis
- Visualize the network using static and interactive graphs

---

##  Technologies Used

- Python
- SpaCy
- Google Gemini API
- Pandas
- NetworkX
- PyVis
- Matplotlib
- Google Colab

---

## Project Workflow

### 1. Text Preprocessing
- Novel text extraction
- Cleaning and normalization
- Sentence segmentation

### 2. Named Entity Recognition (NER)
- Character extraction using SpaCy
- Identification of character name variations

### 3. Character Standardization
- Merging name variants with Gemini LLM
- Creating a final list of canonical characters

### 4. Relationship Extraction
- Sliding window based co-occurrence analysis
- Character pair generation
- Edge weight calculation

### 5. Relationship Simplification
- Semantic relationship generation using Gemini
- Reducing repetitive relationship descriptions

### 6. Graph Construction
- Character nodes
- Relationship edges
- Edge weights based on co-occurrence frequency

### 7. Network Analysis
- Degree Centrality calculation
- Identification of key characters

### 8. Visualization
- Static graph visualization
- Interactive graph visualization using PyVis

---

##  Results

### Character Detection Performance

| Metric | Value |
|----------|----------|
| Actual Characters | 21 |
| Detected Characters | 21 |
| Matched Characters | 21 |
| Recall | 100% |

---

### Most Central Characters

| Character | Degree Centrality |
|------------|-------------------|
| Napoléon | 0.80 |
| Boxer | 0.60 |
| Squealer | 0.50 |
| Snowball | 0.40 |
| Clover | 0.40 |

Napoléon emerged as the most influential character within the network due to its high number of direct connections.

---

##  Outputs

The project produces:

- Character list CSV
- Relationship CSV
- Relationship JSON
- Degree Centrality CSV
- Static network graph (PNG)
- Interactive network graph (HTML)

---

##  Interactive Graph

The interactive graph allows users to:

- Explore character connections
- View edge weights
- Display simplified relationship descriptions
- Analyze the network structure dynamically

---

##  Conclusion

This project demonstrates how NLP, LLMs, and graph analysis can be combined to automatically extract and visualize character relationships from literary texts. The resulting knowledge graph provides an intuitive representation of the social structure within *Animal Farm*.

---

