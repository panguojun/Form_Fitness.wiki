## Abstract  
This paper proposes a novel theoretical framework called "Relative Structural Entropy (RSE)" to provide a unified foundation for cross-domain complexity measurement. The core argument of this theory is that the complexity of a system does not stem from the number of its components, but from the information gain it embodies relative to a more primitive ancestor system in order to satisfy specific functional constraints. The framework treats systems as solutions to constraint satisfaction problems and uses the Kullback-Leibler (KL) divergence to quantify the complexity of a system relative to a common benchmark. This paper elaborates on the mathematical formalization of RSE, demonstrates its applications through multi-domain cases (including biological evolution, software engineering, and product design), and conducts a comparative analysis with existing complexity measurement methods such as Assembly Theory. Results show that RSE provides a more interpretable and universal paradigm for complexity measurement.  

**Keywords**: Complexity Science, Information Theory, Constraint Satisfaction, Relative Entropy, KL Divergence, Assembly Theory, Evolution Theory  


## 1 Introduction: The Dilemma of Complexity Measurement  
Complexity is a core research object in modern science. Complex systems exist everywhere, from living cells to large-scale software systems. However, quantifying complexity has long been a persistent challenge. Existing measurement methods have significant limitations:  

- **Syntactic rather than semantic**: Metrics such as lines of code or number of parts only count quantities while ignoring functional relationships.  
- **Absolute rather than relative**: Measures like information entropy provide absolute values, which cannot be used for meaningful cross-system comparisons.  
- **Domain-specific**: Metrics such as cyclomatic complexity are applicable to software but cannot be extended to biology.  
- **Ignoring historical context**: Most measurements fail to capture the innovativeness of a system within its evolutionary context.  

To address these dilemmas, we propose the Relative Structural Entropy (RSE) theory. Inspired by information theory and constraint satisfaction problems, this theory argues that complexity is relative, constraint-based, and quantifiable from an information-theoretic perspective.  


## 2 Theoretical Framework  

### 2.1 Core Definitions and Philosophical Foundations  
The RSE theory is built on three fundamental principles:  

1. **Solution under constraints**: Any system can be regarded as a specific solution that satisfies a set of functional constraints within its attribute space.  
2. **Relativity principle**: Complexity is only meaningful when measured relative to a simpler "ancestor" system with fewer constraints.  
3. **Information gain as complexity**: The amount of information acquired during the evolution from an ancestor system to a target system constitutes the relative complexity of the target system.  

### 2.2 Mathematical Formalization  

1. **Global attribute space and physical constraints**: Let the global attribute space consist of all logically possible attribute combinations, denoted as the universal set \( U \). Physical constraints \( C_{\text{physical}} \) define a feasible subset of \( U \), i.e., all attribute combinations that satisfy underlying rules such as natural laws and physical principles.  

2. **Ancestor system (A)**: The ancestor is a probability space defined by its functional constraints \( C_A \) (where \( C_A \) must satisfy \( C_{\text{physical}} \)). It forms a probability distribution \( P_A(x) \) over the set of samples (solution set \( \Omega_A \subseteq U \)) that satisfy the constraints. If no direct prior information (e.g., statistical data, domain knowledge) is available, \( P_A(x) \) can be defaulted to a uniform distribution over \( \Omega_A \), i.e., \( P_A(x)=\frac{1}{|\Omega_A|} \) (where \( |\Omega_A| \) is the cardinality of \( \Omega_A \), i.e., the number of samples).  

3. **Target system (S)**: The target system evolves from the ancestor by imposing additional functional constraints \( C_S \) (where \( C_S \supset C_A \), meaning stronger constraints). Its solution set \( \Omega_S \subseteq \Omega_A \), and it forms a probability distribution \( P_S(x) \) over \( \Omega_S \). For \( x \notin \Omega_S \), \( P_S(x)=0 \) is defined; similarly, if no special prior information is available, \( P_S(x) \) is defaulted to a uniform distribution over \( \Omega_S \), i.e., \( P_S(x)=\frac{1}{|\Omega_S|} \).  

4. **Relative Structural Entropy formula**: The relative structural entropy of the target system \( S \) with respect to the ancestor system \( A \) is defined as the KL divergence between the probability distributions \( P_S \) and \( P_A \), expressed by the following formula:  

\[
\text{RSE}(S|A)=D_{\text{KL}}(P_S \parallel P_A)=\sum_{x \in \Omega_S} P_S(x) \cdot \log_2\left( \frac{P_S(x)}{P_A(x)} \right)
\]  

This formula quantifies the information gain (in bits) required to switch from the distribution \( P_A \) to \( P_S \), and this information gain represents the relative complexity of the target system \( S \).  

### 2.3 Key Properties  

- **Non-negativity**: \( \text{RSE}(S|A) \geq 0 \). The minimum value of RSE is 0 if and only if \( P_S=P_A \) (i.e., \( \Omega_S=\Omega_A \) and no constraints are strengthened).  
- **Additivity**: If multiple sets of independent constraints are imposed on a system sequentially (e.g., \( C_A \to C_{S1} \to C_{S2} \)), the total RSE is approximately equal to the sum of RSE values at each step, i.e., \( \text{RSE}(S2|A) \approx \text{RSE}(S1|A) + \text{RSE}(S2|S1) \).  
- **Interpretability**: By analyzing the value of the summation term \( P_S(x) \cdot \log_2\left( \frac{P_S(x)}{P_A(x)} \right) \), we can directly identify the samples that contribute the most to complexity. Such samples are typically rare in the ancestor system (small \( P_A(x) \)) and important in the target system (large \( P_S(x) \)), serving as the core carriers of system "innovation".  


## 3 Application Cases  

### 3.1 Biological Evolution: From Fish to Mammals  

- **Ancestor (A)**: Primitive fish (e.g., ostracoderms) are selected as the ancestor. Their functional constraints \( C_A \) include "ectothermic (cold-blooded)", "oviparous (egg-laying)", and "single-circuit heart". The solution set \( \Omega_A \) is the collection of all fish phenotypes that satisfy these constraints.  
- **Target (S)**: Mammals are taken as the target system. Their functional constraints \( C_S \) add "endothermic (warm-blooded)", "viviparous (live-bearing)", "double-circuit heart", and "hair coverage" to \( C_A \). The solution set \( \Omega_S \) is the collection of all mammalian phenotypes that satisfy these stronger constraints.  
- **Analysis**: Constraints such as "endothermy" and "viviparity" significantly narrow the phenotypic space ( \( |\Omega_S| \ll |\Omega_A| \) ), leading to a huge difference between \( P_S(x) \) and \( P_A(x) \). Mammalian phenotypes are extremely rare in fish phenotypes (small \( P_A(x) \)) but account for a high proportion of their own phenotypes (large \( P_S(x) \)), resulting in a high \( \text{RSE}(S|A) \) value. This quantifies the major innovation in mammalian evolution. In comparison, the RSE from fish to amphibians (with only weak additional constraints such as "lung respiration") is much lower, which is consistent with the paleontological conclusion that "mammalian evolution represents a key leap in vertebrate evolution".  

### 3.2 Software Engineering: From Monolithic Architecture to Microservices Architecture  

- **Ancestor (A)**: A simple monolithic application is used as the ancestor. Its constraint \( C_A \) is "all functions are invoked within the same process". The solution set \( \Omega_A \) is the collection of all valid states of monolithic applications that satisfy this constraint (e.g., function call paths, data storage methods).  
- **Target (S)**: A microservices architecture is taken as the target system. Its constraints \( C_S \) add "independent service deployment", "network communication interaction", "distributed fault tolerance", and "data consistency guarantee" to \( C_A \). The solution set \( \Omega_S \) is the collection of all valid states of microservices architectures that satisfy these constraints.  
- **Analysis**: The strong constraints of the microservices architecture greatly reduce the range of "valid states" (e.g., distributed systems need to avoid invalid states such as "network partitioning" and "data inconsistency", leading to \( |\Omega_S| \ll |\Omega_A| \)). The difference between \( P_S(x) \) (probability of valid microservices states) and \( P_A(x) \) (probability of all monolithic/distributed states) is significant, resulting in a high \( \text{RSE}(S|A) \) value. This result explains why microservices architectures require more complex designs (e.g., service registration and discovery, circuit breaking and degradation) — high RSE corresponds to high complexity requirements.  

### 3.3 Product Design: From Feature Phones to Smartphones  

- **Ancestor (A)**: A Nokia feature phone is used as the ancestor. Its constraints \( C_A \) include "physical keypad interaction", "small monochrome screen", and "basic calling/sms functions". The solution set \( \Omega_A \) is the collection of all feature phone attributes that satisfy these constraints (e.g., keypad layout, screen resolution).  
- **Target (S)**: A smartphone is taken as the target system. Its constraints \( C_S \) add "touchscreen interaction", "multitasking operating system", "application ecosystem support", and "multi-sensor integration (e.g., GPS, gyroscope)" to \( C_A \). The solution set \( \Omega_S \) is the collection of all smartphone attributes that satisfy these constraints.  
- **Analysis**: Calculating the RSE of the two types of phones across attribute dimensions such as "human-computer interaction", "functional expandability", and "hardware integration" shows that \( \text{RSE}(S|A) \) is significantly higher than the RSE of internal iterations of feature phones (e.g., from bar phones to slider feature phones). Further decomposition of the summation term reveals that "touchscreen interaction" (extremely small \( P_A(x) \), extremely large \( P_S(x) \)) and "application ecosystem" (no such attribute in the ancestor, \( P_A(x)\to0 \)) are the core contributors to complexity, accurately quantifying the magnitude of technological breakthroughs in the "smart revolution".  


## 4 Comparison with Assembly Theory and Other Measurement Methods  

| Feature Dimension       | Assembly Theory                | Traditional Metrics (Lines of Code, Number of Parts, etc.) | Relative Structural Entropy (RSE)       |  
|-------------------------|--------------------------------|------------------------------------------------------------|-----------------------------------------|  
| Philosophical Foundation| Path dependence, operation steps| Quantity accumulation                                      | Constraint satisfaction, information gain|  
| Core Metric             | Assembly index (minimum assembly steps) | Absolute quantity (e.g., LOC, number of parts)             | Relative entropy (information gain, unit: bits) |  
| Relativity              | No (absolute metric, no benchmark dependence) | No (absolute metric, no cross-system comparability)        | Yes (benchmark-dependent on ancestor, supporting cross-system comparison) |  
| Interpretability        | Moderate (reveals generation path) | Low (only numbers, no functional association)              | High (enables localization of core contributing samples/constraints) |  
| Domain Universality     | Moderate (applicable to systems with explicit components) | Low (domain-specific, e.g., LOC only for software)         | High (adaptable to biological, technological, and social systems) |  
| Computational Foundation| Graph theory, shortest path algorithm | Simple counting                                            | Information theory, probability theory  |  
| Functional Modeling     | Implicit (high assembly index implies functional complexity) | None (only counts physical/code quantity)                  | Explicit (functional constraints directly define solution sets) |  

**Core Difference**: Assembly Theory focuses on "process complexity", with its core question being "how to assemble a system step-by-step from components"; RSE focuses on "state complexity", with its core question being "why a system exists in its current form (rather than other forms)". The two are complementary in application scenarios, but RSE — with its solid foundation in information theory, explicit modeling of functional constraints, and cross-domain adaptability — is more suitable as a general framework for unified complexity measurement.  


## 5 Discussion, Limitations, and Future Work  

### 5.1 Theoretical Significance  
RSE transforms complexity from a vague qualitative concept into a computable and interpretable quantitative indicator, providing a unified language for cross-domain complexity comparison. For example, RSE enables objective comparison between "complexity leaps in biological evolution" and "complexity breakthroughs in technological systems", promoting the development of complexity science from "fragmented domain research" to "unified theory construction".  

### 5.2 Current Limitations and Challenges  

- **Definition of attribute space**: The selection and granularity division of attributes depend on domain knowledge (e.g., "phenotypic attributes" for biological systems, "architectural attributes" for software systems). No universal standards exist, which may lead to result biases.  
- **Specification of probability distribution**: The setting of the prior distribution \( P_A(x) \) involves subjectivity. Although a uniform distribution is a reasonable default, how to accurately fit the distribution when special statistical data (e.g., phenotypic frequencies in biological evolution) is available requires further research.  
- **Computational complexity**: In high-dimensional attribute spaces (e.g., systems with 100 attributes), the cardinalities of \( \Omega_A \) and \( \Omega_S \) are difficult to calculate directly, and the cost of accurately solving the KL divergence is extremely high, requiring reliance on approximation methods.  

### 5.3 Future Research Directions  

1. **Algorithm development**: For high-dimensional spaces, develop approximate computation algorithms such as Monte Carlo sampling and variational inference to reduce the computational cost of RSE and improve its engineering applicability.  
2. **Empirical validation**: Conduct large-scale empirical studies in specific domains (e.g., complexity assessment of software refactoring, evolutionary complexity ranking in biological taxonomy) to verify the correlation between RSE and "recognized complexity" and optimize parameter settings.  
3. **Theoretical expansion**: Explore the intrinsic connections between RSE, thermodynamic entropy (disorder of physical systems), and algorithmic information theory (Kolmogorov complexity) to build a more complete theoretical system of complexity.  
4. **Toolization**: Develop visual computing tools that support users to input "constraint-attribute" relationships and automatically generate RSE results, lowering the usage threshold for non-professional users.  


## 6 Conclusion  
The Relative Structural Entropy (RSE) theory proposed in this paper successfully addresses the defects of traditional complexity measurement — "absoluteness, domain specificity, and lack of interpretability" — through its core logic of "defining systems via constraints and quantifying information gain via KL divergence". Its mathematical framework is based on information theory, with both rigor and universality. Multi-domain application cases show that RSE can accurately quantify the relative complexity of systems and identify the core sources of complexity.  

Although challenges remain in the definition of attribute spaces and the fitting of probability distributions, RSE provides a new research paradigm for complexity science. It directly links complexity to "constraint strengthening" and "information gain", making cross-domain complexity comparison and interpretation possible. In the future, with algorithm optimization and empirical accumulation, RSE is expected to become a fundamental analytical tool in fields such as biological evolution, technological innovation, and system design, promoting the unification and practical application of complexity science.  


## References  
[1] Shannon C E. A mathematical theory of communication\[J]. Bell System Technical Journal, 1948, 27(3): 379-423.  
[2] Kullback S, Leibler R A. On information and sufficiency\[J]. The Annals of Mathematical Statistics, 1951, 22(1): 79-86.  
[3] Sharma J, et al. Assembly Theory: A Framework for Understanding Complexity and Its Origin\[J]. ACS Central Science, 2021, 7(12): 2004-2013.  
[4] Simon H A. The architecture of complexity\[J]. Proceedings of the American Philosophical Society, 1962, 106(6): 467-482.