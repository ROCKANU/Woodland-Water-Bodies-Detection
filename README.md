# Detection of Woodland and Waterbodies using High-Resolution Satellite Images

**Authors:**
- Anushri Tiwari
- Anirudhh Behera
- Badal Singh
- Dhruv Chandak
- Archana R Raut

**Affiliation:**  
CSE Department, G H Raisoni College of Engineering, Nagpur, India  
**Email:**  
- anushri.tiwari.cse@ghrce.raisoni.net  
- anirudhh.behera.cse@ghrce.raisoni.net  
- badal.dashmer.cse@ghrce.raisoni.net  
- dhruv.chandak.cse@ghrce.raisoni.net  
- archna.raut@raisoni.net  
**ORCID ID:** [0000-0003-4192-6267](https://orcid.org/0000-0003-4192-6267)

---

## Abstract

The increasing encroachment of people into urban areas and industrial production activities have led to significant environmental alterations, notably deforestation and the depletion of water bodies. These resources are critical for sustaining ecosystems and ensuring water safety. Traditional monitoring methods, such as field assessments and manual data collection, are tedious, labor-intensive, and often unreliable. This paper presents an effective system that integrates high-resolution satellite imagery with machine learning to automatically detect and monitor woodlands and water bodies. Using models like Faster R-CNN for object detection and Graph Neural Networks (GNNs) for spatial analysis, the system efficiently identifies and counts trees and water bodies. The combination of these models offers an advanced solution for environmental assessment, especially in rapidly urbanizing cities like Nagpur.

**Keywords:** Satellite imagery, machine learning, environmental monitoring, woodland detection, water body detection, Faster R-CNN, Graph Neural Networks, urbanization.

---

## 1. Introduction

The world’s population is rapidly shifting to urban areas, which is contributing to deforestation and the shrinking of water bodies. These changes pose significant environmental challenges, particularly in urban zones where infrastructure development is causing gradual loss of natural resources. Monitoring these changes is critical, but traditional methods like field surveys and aerial photography are insufficient due to their labor-intensive nature and limited accuracy.

With the advent of satellite imagery, the ability to monitor large-scale environmental changes has improved significantly. High-resolution satellite images, when combined with machine learning techniques, offer a more effective way to detect and monitor woodlands and water bodies. This research aims to develop an automated system for tracking these natural resources, providing urban planners and environmentalists with a valuable tool for decision-making.

---

## 2. Problem Statement

### Challenges:
- **Rapid Urbanization:** Leads to deforestation and changes in water bodies.
- **Inefficiency of Traditional Monitoring Methods:** Conventional methods are time-consuming, inaccurate, and limited in scope.
- **Monitoring Remote Areas:** Difficulty in accessing certain regions for monitoring illegal activities like logging.

---

## 3. Proposed Methodology

### 3.1 Data Collection and Pre-processing
Satellite images were collected from sources like Sentinel-2 and Landsat-8. Pre-processing involved:
- Noise filtering
- Image contrast adjustment
- Feature extraction (e.g., NDVI for vegetation)

### 3.2 Graph Construction: Nodes and Edges
Each identified tree and water body is treated as a node, and their spatial relationships are captured as edges.

### 3.3 Detection and Model Training
The Faster R-CNN model is used for initial object detection. The system detects trees and water bodies by identifying bounding boxes around them. GNNs are applied to enhance spatial relationships, improving detection and counting accuracy.

### 3.4 Evaluation and Visualization
The system's performance is evaluated using metrics such as precision, recall, and F1-score. Visualizations are generated to show the identified trees and water bodies on maps.

---

## 4. Results and Discussion

### 4.1 Performance Metrics

| Metric      | Tree Detection | Water Body Detection |
|-------------|----------------|----------------------|
| Precision   | 93.5%          | 80%                  |
| Recall      | 92.8%          | 80.2%                |
| F1-Score    | 93.1%          | 79.5%                |
| Accuracy    | 94%            | 80%                  |

The results demonstrate that the system performs efficiently in detecting trees and water bodies, with high precision and recall rates, especially for tree detection.

### 4.2 Future Directions
- **Real-time Monitoring:** The system can be extended for real-time environmental monitoring.
- **Multi-Spectral Data Integration:** Using multi-spectral imagery can improve detection reliability.
- **Climate Change Monitoring:** The system can help track long-term environmental changes related to climate change.

---

## 5. Conclusion

This research successfully developed an automated system for woodland and water body detection using high-resolution satellite imagery and advanced machine learning techniques. The integration of Faster R-CNN with GNNs provided improved spatial relationship modeling, enhancing the accuracy of the system. The proposed solution can be scaled for use in urban planning and environmental conservation, offering valuable insights into natural resource management.

---

## References

1. D. Moharram, X. Yuan, and D. Li, "Tree Seedlings Detection and Counting Using a Deep Learning Algorithm," Applied Sciences, vol. 13, no. 2, p. 895, 2023.
2. T. He, H. Zhou, C. Xu, J. Hu, X. Xue, et al., "Deep Learning in Forest Tree Species Classification Using Sentinel-2 on Google Earth Engine," Sustainability, vol. 15, no. 3, p. 2741, 2023.
3. P. Lavania, R. K. Singh, et al., "Unveiling the Green Guardians: Mapping and Identification of Azadirachta Indica Trees," The Egyptian Journal of Remote Sensing and Space Sciences, vol. 27, no. 3, pp. 491-500, 2024.
4. M. Chen, Y. Zhao, et al., "Comparative Analysis of Deep Learning Models for Surface Water Detection and Monitoring," Journal of Hydrology, vol. 597, pp. 125-134, 2023.
5. M. Ataş and A. Talay, "Development of Automatic Tree Counting Software from UAV-Based Aerial Images," arXiv, Jan. 2022.

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
