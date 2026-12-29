# Uncovering Academic Profiles via Dimensionality Reduction

## 1. Problem Statement
Raw grade averages hide trade-offs between subjects, which makes it hard for academic advisors to see how students differ. This project reduces eight subject scores to two or three dimensions using PCA, t-SNE and UMAP, groups students into learning profiles and recommends support for each group.

## 2. Summary of Findings
- Two principal components retain 87.8% of the variance, and three retain 96.0%.
- PC1, with 65.2%, represents overall academic performance.
- PC2, with 22.6%, represents band and physical education, which are almost unrelated to academic scores.
- PC3, with 8.2%, separates STEM preference from humanities preference.
- Four student profiles were identified: 9 high performers, 22 and 25 students in two humanities focused groups, and 44 students who need academic support.
- 12 students have an academic average below 40 and should be supported first.
- No separate group of STEM specialists appears in this data.

## 3. Dataset Description
The file `student_grades.csv` holds 100 students with no missing values or duplicates.

| Column | Meaning |
|---|---|
| student_id | Unique student identifier |
| math, science, cs | STEM subjects |
| english, history, spanish | Humanities and language subjects |
| band, physed | Music and physical education |

## 4. Project Files
| File | Contents |
|---|---|
| `Student_Profiles_PCA.ipynb` | Data exploration, PCA, student profiles and advising tools |
| `Student_Profiles_tSNE.ipynb` | t-SNE tuning, UMAP comparison and map evaluation |
| `README_Student_Profiles.md` | Project documentation |
| `student_grades.csv` | Dataset |

## 5. How to Run
1. Open https://colab.research.google.com and upload a notebook.
2. Select Runtime, then Run all.
3. Upload `student_grades.csv` when prompted.

Each notebook runs on its own. t-SNE and UMAP positions may differ slightly between library versions.

## 6. Methodology
1. **Inspection:** checked data types, missing values, duplicates, score limits, distributions and correlations.
2. **Preprocessing:** kept the student identifier aside and standardised the eight scores.
3. **PCA:** used a scree plot and cumulative variance to choose components, then produced 2D and 3D projections, loadings and a biplot.
4. **t-SNE:** tested perplexity values from 5 to 50 and several learning rates. A perplexity of 30 and a learning rate of 200 were selected.
5. **Comparison:** placed PCA, t-SNE and UMAP side by side.

## 7. Additional Features
| Feature | Purpose |
|---|---|
| K-Means student profiles | Turns the visual maps into named groups, with silhouette and stability checks |
| Embedding quality scores | Compares the maps with trustworthiness and neighbour preservation, in addition to visual judgement |
| Student support report | Gives each student a profile, a STEM to humanities gap and a priority level |
| New student profiler | Places a new set of grades on the map and flags unusual profiles |
| UMAP comparison | Provides a second non-linear view of the students |

Running the notebooks also creates `student_support_report.csv` and `student_embeddings.csv`.

## 8. Results

### 8.1 Student Profiles
| Profile | Students | Typical pattern |
|---|---|---|
| All-Round High Performers | 9 | Academic averages of about 85 to 94 |
| Humanities Focus, high band and PE | 22 | Humanities above STEM, strong band and physical education |
| Humanities Focus, lower band and PE | 25 | Humanities above STEM, lower band and physical education |
| Needs Academic Support | 44 | Academic averages of about 42 to 48 |

The silhouette score for four profiles is 0.35, which indicates that the groups overlap to some degree. The grouping was stable across random starts, with an adjusted Rand index of 0.97.

### 8.2 Map Comparison
| Method | Trustworthiness | Neighbour preservation | Profile silhouette |
|---|---|---|---|
| PCA | 0.975 | 0.749 | 0.433 |
| t-SNE | **0.982** | **0.771** | 0.488 |
| UMAP | 0.976 | 0.735 | **0.517** |

For all three measures, higher is better.

## 9. Business Recommendations
| Group | Action |
|---|---|
| All-Round High Performers | Advanced courses, competitions and peer mentoring roles |
| Humanities Focus, high band and PE | Structured STEM practice, using music and sport to keep engagement |
| Humanities Focus, lower band and PE | STEM practice and encouragement to join clubs and activities |
| Needs Academic Support | Small group tutoring, starting with the 12 high priority students |

- Review profiles each term to see whether students move between groups.
- Identify STEM leaning students individually using the support report.
- Confirm every decision with teacher judgement.

## 10. Conclusion
Dimensionality reduction shows that the eight subject scores are mainly driven by two factors: overall academic performance, and participation in band and physical education. A smaller third factor separates STEM from humanities preference.

PCA is the most suitable method for advising because its axes can be explained in plain terms and new students can be placed on the same map. t-SNE preserved neighbourhoods slightly better, and UMAP showed the profiles most distinctly, so both are useful for exploration. The improvement over PCA is small because the subject scores are strongly and almost linearly related.

## 11. Limitations
- The sample has only 100 students from a single set of grades.
- Attendance, background and progress over time are not included.
- Distances between separate groups on t-SNE and UMAP maps should not be over-interpreted.
- Humanities averages are higher than STEM averages overall, which may reflect differences in grading.
- The profiles are a guide for support and should not be used as permanent labels.

## 12. Future Scope
- Collect grades over several terms and track movement between profiles.
- Compare standards across subjects before judging a student's strengths.
- Build a dashboard for advisors.
