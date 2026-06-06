# Input data
patient_variants = [
    ("BRCA1", "rs123", 0.0002, "HIGH", 1),
    ("TP53", "rs456", 0.03, "HIGH", 2),
    ("CFTR", "rs789", 0.0001, "MODERATE", 4),
    ("BRCA2", "rs101", 0.005, "LOW", 0),
    ("CFTR", "rs202", 0.0005, "HIGH", 10)
]

disease_genes = {"BRCA1", "CFTR"}

# Impact severity ranking
impact_rank = {"HIGH": 2, "MODERATE": 1}

# Filter and rank variants
filtered = [
    v for v in patient_variants
    if v[0] in disease_genes and      # Located in disease-associated gene
       v[2] < 0.01 and               # Population frequency < 0.01
       v[3] in ("HIGH", "MODERATE") and  # Impact is HIGH or MODERATE
       v[4] <= 5                     # Not present in more than 5 healthy individuals
]

# Sort by lowest frequency, then highest impact severity
filtered.sort(key=lambda v: (v[2], -impact_rank[v[3]]))

# Output: list of (gene_name, variant_id)
result = [(v[0], v[1]) for v in filtered]
print(result)
