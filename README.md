# CivicLens

**AI-powered civic infrastructure monitoring and intelligent issue resolution.**

CivicLens is a software-only personal project designed to help citizens report road and footpath damage and help maintenance teams prioritise, track and verify repairs. The initial scope is a neighbourhood-scale prototype, not an official municipal service.

## Problem statement

Civic issues such as potholes and damaged footpaths can be reported multiple times, making it difficult to identify distinct problems and decide which repairs should be addressed first. Traditional complaint submission alone does not provide a clear path from reporting to verified resolution.

## Proposed solution

CivicLens will combine computer vision, geospatial analysis and decision-support algorithms to turn citizen reports into actionable maintenance tasks.

1. A citizen submits a photo, location and optional description.
2. A vision model identifies the type of visible damage.
3. Nearby reports are compared to flag possible duplicates for review.
4. A priority score considers visible severity, location and available context.
5. A maintenance team reviews the queue, assigns work and updates its status.
6. Before-and-after photos support human verification of the repair.



## Planned features



### Citizen portal

- Submit geotagged issue reports with images.
- View nearby reports and track complaint status.



### AI and geospatial engine

- Detect potholes and damaged footpaths from images.
- Flag potential duplicate reports using location and image similarity.
- Estimate visible severity and explain priority scores.
- Group issues geographically to support maintenance planning.



### Maintenance dashboard

- View issues on an interactive map.
- Review a prioritised work queue and assign tasks.
- Track repairs and review before-and-after evidence.



## Proposed technology stack

| Component | Technology                                             |
| --------- | ------------------------------------------------------ |
| Frontend  | Next.js, TypeScript, Tailwind CSS                      |
| Backend   | Python, FastAPI                                        |
| AI/ML     | PyTorch, OpenCV, object detection and image embeddings |
| Database  | PostgreSQL, PostGIS                                    |
| Maps      | Leaflet, OpenStreetMap                                 |
| Testing   | Pytest and frontend tests                              |



## Planned repository structure
```text
CivicLens/
├── frontend/
├── backend/
├── ml/
│   ├── training/
│   ├── inference/
│   └── evaluation/
├── docs/
├── tests/
├── .gitignore
├── LICENSE
└── README.md
```



## Development roadmap

- [ ] Define requirements, architecture and evaluation criteria.
- [ ] Identify licensed datasets and prepare training data.
- [ ] Train and evaluate a damage detection model.
- [ ] Build the backend and geospatial database.
- [ ] Develop the citizen reporting portal.
- [ ] Implement duplicate detection and priority scoring.
- [ ] Build the maintenance dashboard and repair verification workflow.
- [ ] Test the end-to-end prototype and document results.
- [ ] Deploy a demonstration and complete documentation.



## Evaluation

The prototype will be evaluated using detection precision and recall, duplicate-matching accuracy, priority-ranking usefulness and end-to-end workflow tests. Results will be documented once experiments are completed.

## Scope and limitations

- No dedicated hardware or IoT devices are required.
- Initial maintenance workflows will use a simulated team; municipal integration is not assumed.
- Model predictions and priority scores are decision-support outputs, not verified safety assessments.
- Location and image privacy, dataset licensing and human review will be considered throughout development.



## Project status

**Planning and initial setup.** Features listed above are planned, not yet implemented.

## License

This project is licensed under the MIT License. See LICENSE for details.
