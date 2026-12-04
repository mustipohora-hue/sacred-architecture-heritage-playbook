# 3D Laser Scanning and Scan-to-BIM for Preventive Conservation of Historic Buildings

> **Summary:** 3D laser scanning records the existing geometry of a historic building as a point cloud, and scan-to-BIM organises that cloud into an information model carrying material, date, damage and intervention history, giving long-term monitoring, repair design and approval submissions a comparable data base. It is a powerful tool for condition survey, but it does not replace expert judgement about the causes of decay.
>
> Canonical guide: [English](https://arch.gqming.com/en/insights/lidar-bim-heritage-documentation/) · [简体中文](https://arch.gqming.com/insights/lidar-bim-heritage-documentation/)

## What it is, and what it is not

Terrestrial laser scanning emits laser pulses and measures the returns, capturing millions of spatial points in a short time to form a point cloud. Scan-to-BIM then uses that cloud as evidence to build a three-dimensional model with attached information, so that it is not merely a shape but a carrier of element data and management data. Together they give a historic building a measurable, comparable and durable record of its existing condition.

It is important to be clear that this is not a substitute for an expert condition survey. A point cloud records where things are now; it does not say why a timber beam has split, why a wall is damp or why a foundation has settled unevenly. Damage diagnosis, materials testing and significance assessment still require experienced conservation architects, structural engineers and other specialists. Scanning and modelling give professional judgement a better base drawing and better data. They do not give the answer.

## The standard workflow

1. Define purpose and scope: the use (monitoring, repair design, approval submission, archive), the extent of building, key areas and the depth of deliverables.
2. Establish a control network: stable control points inside and outside the building, with a unified coordinate and height datum so that scans from different dates can be compared.
3. Scan on site: set up stations to cover interiors, exteriors, roofs, basements and hidden spaces, and take high-resolution photographs for texture and detail interpretation.
4. Register and process: join station clouds into one coordinate system, remove noise, thin the data and check registration quality.
5. Extract 2D outputs: produce plans, elevations, sections, orthophotos and deformation maps from the cloud.
6. Model in BIM: build the model from the cloud with on-site verification, and assign element attributes to the agreed depth.
7. Review and hand over: check the model against the cloud and the building, then issue a deliverables register, data notes and metadata.

## LOD, LOI and heritage-specific attributes

In BIM, level of detail (LOD) describes how detailed the geometry is, and level of information (LOI) describes how complete the data is. For new buildings both usually follow design and construction needs; for historic buildings the purpose must set the depth. A model for monitoring needs the real geometry of key elements rather than idealised shapes; a model for repair design needs enough detail at damaged areas. Higher is not automatically better, since greater depth means higher cost, longer programme and larger data, and should be agreed according to need.

The real value of a heritage BIM lies in its attributes. Beyond the usual type and size, consider recording material and craft, date of construction or repair, damage type and location, intervention history (when, by whom, how), significance rating, protection requirements and the source of monitoring data. These need a consistent classification code so that future repair, routine maintenance and research can search and tabulate them.

## Main uses

- Condition monitoring: re-survey on the same control network at intervals and compare clouds to detect slow change such as tilt, settlement or crack growth.
- Deformation comparison: compare scans against a design datum, an ideal vertical or an earlier record to support structural interpretation.
- Repair design: give designers an accurate base to quantify loss, number elements and prepare replacement schedules.
- Approvals and communication: present existing condition and proposals to heritage, planning and fire authorities using consistent drawings, imagery and models.
- Digital archive: build a base that can be kept up to date for future maintenance, research and interpretation.

## Typical deliverables

| Deliverable | Main content | Typical use |
| --- | --- | --- |
| Raw and registered point cloud | Point cloud data in a unified coordinate system with registration notes | Archive, reprocessing, future comparison |
| Orthophotos and elevations | True-scale elevations, plans and sections derived from cloud and imagery | Existing-condition drawings, damage mapping, design base |
| Deformation and deviation maps | Visualised differences between epochs or against a reference plane | Monitoring, structural interpretation |
| BIM model | Built to the agreed LOD with heritage-specific attributes | Design coordination, management, interpretation |
| Damage and intervention register | Damage classification, location, photographs and intervention history | Maintenance planning, research |
| Data notes and metadata | Equipment, dates, coordinate system, extent, quality-check records | Long-term usability and traceability |

## Data governance and long-term preservation

Survey data often outlives the software used to model it, so governance should be designed from the start. The contract should settle data ownership and rights of use, delivery formats, metadata requirements, backup and storage arrangements, and access and confidentiality. As to formats, favour open and widely supported exchange formats for the raw point cloud, imagery and model, and keep both the original and the converted files rather than relying on one product's proprietary format.

An archive is not a one-off deliverable but a foundation that is kept up to date. After each repair or monitoring round, update the model attributes and intervention record and keep versions. Our sister studio at https://ai.gqming.com focuses on software and AI engineering, including data and knowledge-base platforms.

## Limits to understand, and procurement tips

Laser scanning has limits. Occlusion makes roof voids, deep bracket sets, mezzanines and narrow spaces hard to cover; glass, mirrors, water and bright metal produce reflective noise; dark or damp surfaces may affect returns; and the geometry of intricate carving and small elements is difficult to capture fully. Turning a cloud into a model also involves interpretation: different modellers may read element boundaries and materials differently from the same cloud, so on-site verification and people with heritage experience are needed. Accuracy depends on the equipment used and the project requirements, and should be specified in the brief according to purpose rather than promised in general terms.

- Define the purpose first, then agree extent, depth and accuracy, rather than assuming higher is better.
- Ask for registration quality checks and records of how the model was verified against the cloud.
- Ask for open-format data and documentation as part of delivery, to avoid lock-in to one product.
- Choose a team with conservation experience so the model is both accurate and able to carry conservation information.

We are a planning, design and design-advisory studio; we do not undertake EPC or construction, and design stays independent. To discuss the extent and depth of a survey, use the online assessment form on this site or write to arch@gqming.com.

> **说明**：This guide is a general technical introduction; the specific scheme, accuracy and depth of deliverables must be set in light of project requirements, equipment capability and the views of the competent authorities.


## FAQ

### Can laser scanning replace a condition survey of a historic building?

No. Scanning records existing geometry; the causes of decay, material condition and significance still need specialists on site, with testing where needed. Scanning is a tool that gives the survey a better base and better data.

### Is a higher LOD always better for a heritage BIM?

No. Purpose should set the depth: monitoring needs real geometry of key elements, repair design needs enough detail at damaged areas. Greater depth brings higher cost, longer programme and larger data, so it should be agreed according to need.

### How do we keep survey data usable in the long term?

Settle ownership, formats and metadata in the contract, use open and widely supported formats, keep original and converted files, maintain backups, and update attributes and versions after every repair or re-survey.

### Does Gongqiao carry out construction after the scan and model are done?

No. We are a planning, design and design-advisory studio; we do not undertake EPC or construction, and design stays independent. Use the online assessment form on this site or write to arch@gqming.com to discuss the scope of a survey.


---

Maintained by [Gongqiao Architecture](https://arch.gqming.com/en/) · Contact: `arch@gqming.com`
