# Toward Human-Perceptual Faithfulness in AI-Generated Faces
## Official Conference Poster Repository

### 📢 Update Notice
Current AI generative models exhibit remarkable capabilities in producing visually plausible human faces. However, high visual quality does not inherently translate to human-perceptual reliability. Modern systems frequently struggle with subtle semantic alignments, resulting in uncanny artifacts, identity shifts, and the failure to capture nuanced affective states.FaceFaith-Bench is the first large-scale, unified subjective evaluation framework designed to quantify "face faithfulness" across three foundational generation paradigms: Text-to-Image (T2I), Image-to-Video (I2V), and Text-to-Video (T2V). Moving beyond generic text-video similarity metrics, this benchmark systematically investigates the semantic gap by assessing models on three critical human-centered dimensions: Emotional Accuracy, Identity Consistency, and Perceptual Naturalness.

🌟 Key DimensionsT2V - Emotional Accuracy: Evaluates the capacity of video generation models to faithfully render intended emotional semantics. It reveals that while models excel at high-arousal basic emotions (e.g., Enjoyment), they systematically fail to capture subtle, self-conscious affective states (e.g., Shame, Embarrassment).I2V - Identity Consistency: Addresses the inherent trade-off between driving expressive facial motion and preserving the distinctive biometrics of the source subject.T2I - Perceptual Naturalness: Investigates the biophysical logic of synthetic faces. This module identifies recurring synthesis failures such as the "Aging Paradox", where locally plausible age textures (e.g., wrinkles) are mismatched with an underlying youthful facial scaffold (e.g., plump cheeks, tight jawline).

📊 Dataset Scale & Evaluation Protocol
The benchmark is built upon a rigorous subjective evaluation protocol adhering to standard methodologies, yielding tens of thousands of human ratings to serve as a robust gold standard.
![Uploading image.png…]()

🤖 Models EvaluatedFaceFaith-Bench provides a comprehensive cross-examination of state-of-the-art open-source and proprietary architectures:Video Generation (T2V & I2V): SeeDance-Pro , Vidu Q1 , Sora , Wan 2.1 , CogVideoX , and Hailuo-02.Image Generation (T2I): Recraft-v3 , GPT-4o , HiDream-11-Dev , FLUX-dev , Stable Diffusion 3.5 Large , Stable Diffusion XL , CogView4-6B , and Stable Diffusion 1.5.

**Code & Dataset will be fully released before May 4, 2026.**
Stay tuned for the official release.
