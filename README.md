<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dhy-ani/dhy-ani/output/github-contribution-grid-snake-dark.svg">
  <img alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/dhy-ani/dhy-ani/output/github-contribution-grid-snake.svg">
</picture>

## dhyani soni

I build AI tools that show their sources, and say *unavailable* instead of making things up.

CS + AI at NJIT (Honors College, May 2027) · Break Through Tech AI Fellow at Cornell Tech · Agentic AI Engineering Intern at TCS

<kbd>[portfolio](https://dhy-ani.github.io/portfolio/)</kbd> &nbsp; <kbd>[linkedin](https://linkedin.com/in/dhyani-soni)</kbd> &nbsp; <kbd>[email](mailto:dhyanisoni05@gmail.com)</kbd>

> [!TIP]
> **Shipping right now:** [ReviewLens](https://review-lens-ai-roan.vercel.app) and [Atlas](https://dhy-ani.github.io/atlas/) are both live. Click through, they're real.

---

### Live and in use

| | What it is | Try it |
|---|---|---|
| **ReviewLens** | Multi-user review analysis. Pulls real Google Maps reviews and turns them into insight; if a fetch fails, the run fails and says why. No sample data, ever. | [live](https://review-lens-ai-roan.vercel.app) · [code](https://github.com/review-lens-ai/review-lens-ai) |
| **Atlas** | Group trip planner on a 3D satellite globe. Agents research live flights, stays, and five years of climate data, then merge everyone's survey into one itinerary. | [live](https://dhy-ani.github.io/atlas/) · [code](https://github.com/dhy-ani/atlas) |

<details>
<summary><b>More things I've built</b></summary>
<br>

| Project | What it does | Stack |
|---|---|---|
| [**SenseLense**](https://github.com/dhy-ani/senselense) | Real-time multimodal sentiment analysis for sales calls. Best AI Analytics, HackHers (ADP Challenge) | Presage · ElevenLabs · Gemini |
| [**AgentWeave**](https://github.com/dhy-ani/AgentWeave) | Clothing recommendations from a photo: YOLOv5 body detection, CLIP embeddings, FAISS search | Python · React · Firebase |
| [**LinkedIn Restyle**](https://github.com/dhy-ani/nexus) | LinkedIn-style SPA with AI outreach guidance, 96% backend test coverage, CI/CD on Render | React · Flask · PostgreSQL · Docker |
| [**DermaTag**](https://github.com/dhy-ani/dermaTag) | Webcam skin-condition classifier with a custom CNN and product suggestions | PyTorch · FastAPI · React |

</details>

---

### The path so far

```mermaid
gitGraph
  commit id: "NJIT · CS + AI"
  branch ux-research
  commit id: "25+ user interviews"
  checkout main
  merge ux-research
  branch cnalab
  commit id: "pose estimation +35%"
  commit id: "1st @ Honors Forum"
  checkout main
  merge cnalab
  branch tcs
  commit id: "suPRvisor v1"
  commit id: "rebuilt as true agents"
  checkout main
  merge tcs
  branch cornell-tech
  commit id: "AmEx fair-lending"
```

<details>
<summary><b>Agentic AI Engineering Intern</b> · Tata Consultancy Services, BFSI</summary>
<br>

- Built **suPRvisor**, a serverless multi-agent peer review pipeline (AWS Bedrock, Lambda, SQS, DynamoDB) that reviews SQL stored procedures and reporting deliverables for a live client
- Designed the architecture, then led a full rebuild after realizing v1 wasn't truly agentic
- Fixed race conditions, idempotency bugs, and DynamoDB eventual-consistency failures
- Won TCS's Value Creating Intern Award for Best Presentation Skills

```diff
- manual review:   2 hours per report
+ suPRvisor:      15 seconds per report
```

</details>

<details>
<summary><b>AI Studio Fellow</b> · Break Through Tech AI at Cornell Tech × American Express</summary>
<br>

- Building fair-lending credit risk models, benchmarking logistic regression against XGBoost and LightGBM
- Designed a profit-vs-inclusion-gap metric that shows what approving thin-file borrowers costs and returns

</details>

<details>
<summary><b>Research Intern</b> · CNALab, NJIT</summary>
<br>

- Improved pose-estimation keypoint detection by 35% for aquatic therapy rehabilitation (OpenCV, CUDA)
- Placed 1st at the NJIT Honors Interdisciplinary Research Forum

</details>

<details>
<summary><b>UX Research Assistant</b> · NJIT Department of Informatics</summary>
<br>

- Ran 25+ one-on-one interviews with older adults to surface usability needs
- Turned findings into storyboards, personas, and journey maps that guided interface decisions

</details>

---

### Where the work happens

```geojson
{
  "type": "FeatureCollection",
  "features": [
    { "type": "Feature", "properties": { "name": "NJIT · CNALab · Informatics" }, "geometry": { "type": "Point", "coordinates": [-74.1784, 40.7424] } },
    { "type": "Feature", "properties": { "name": "Cornell Tech · AI Studio" },    "geometry": { "type": "Point", "coordinates": [-73.9558, 40.7556] } },
    { "type": "Feature", "properties": { "name": "TCS · Edison, NJ" },           "geometry": { "type": "Point", "coordinates": [-74.4121, 40.5187] } }
  ]
}
```

---

### Toolbox

> [!NOTE]
> **Daily:** Python · TypeScript · React · FastAPI · AWS (Bedrock, Lambda, DynamoDB) · Terraform
>
> **ML:** PyTorch · scikit-learn · XGBoost · LightGBM · OpenCV · CLIP · FAISS
>
> **Also:** Flask · Next.js · Supabase · Firebase · Docker · PostgreSQL · C++

### Right now

- [x] Ship ReviewLens
- [x] Ship Atlas
- [ ] Finish the AmEx fair-lending model
- [ ] NVIDIA deep learning courses through Rewriting the Code
- [ ] Graduate, May 2027

<sub>Off the clock: tennis, crochet, painting, and learning French, slowly but genuinely.</sub>
