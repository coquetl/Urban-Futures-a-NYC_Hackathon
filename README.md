# 🌆 Urban-Futures-a-NYC_Hackathon

**Co-creating Climate Resilience in New York City**  
Presented by the **American Museum of Natural History** and **LEAP / NSF**  
In collaboration with **NVIDIA** and **STARR Whitehouse**


---

## 🤖 Team project description:
The presentation of our project with the details is file Hadrosaur Footprints January 2026 Hackathon FINAL PRESENTATION.pdf
The goal of our project was to evaluate and measure the impact of Rain garden on flooding scenario in the neighborough of Flushing, Queens.
From these results, we built a tool to help the community prioritazing the maintenance of rain garden.

Our project is composed of two parts:

### 1) Flooding Simulation
Using the EPA Storm Water Management Model.

### 2) App Rain Garden Decision support tool with interactive map
Accessible through the dashboard.html file in the dashboard app.

The goal 
---

## 📘 Program Information & Resources

Canva workspace for program information, schedules, datasets, resources, and computing instructions:

🔗 https://www.canva.com/design/DAG9wIqujLE/xNU1ImmGPbOkMAmWXa7M0w/view?utm_content=DAG9wIqujLE&utm_campaign=designshare&utm_medium=link&utm_source=viewer



##  AI Resilience Agent — *The Resilience Agent*

🔗 **Live application:**  
http://nyc-resilience-eb.eba-3cjq6jn9.us-east-1.elasticbeanstalk.com/

The **Resilience Agent** is an AI-powered system designed to support climate resilience decision-making in New York City by translating complex, multi-source risk data into actionable insight.

---
  
  
Flooding details:  
GI_summary.ipynb uses the files of Geo location of neighbours and green infrasrtucture : raw_Green_Infrastructure_-1640563199456598377.csv and raw_nta_geojson_file.txt  
  
To filter the Green Infrastructures in the zones : gi_filtered_qn25_qn26_qn27.csv  
To extract the main characteritics of the neighboroughs (size, cooridnates, area, ...) : gi_summary_by_nta.csv  
  
With file mapping_data.ipynb you can then plot it to visualize it.  
  
The generated_inp files are taken by Modeling.ipynb as parameters for the simulation.  
The outputs files are then stocked and concatenate to create subcatchment_runoff_summary_all_models.csv  
   


