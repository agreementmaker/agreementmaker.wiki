The [Linear Weighted Combination Matcher](https://github.com/agreementmaker/agreementmaker/blob/master/AgreementMaker-OSGi/AgreementMaker-Matchers/src/main/java/am/matcher/Combination/CombinationMatcher.java#L17) (LWC) merges the results of multiple matching algorithms into one unified result.  It allows AgreementMaker to take advantage of multiple matching algorithms, each having their own strengths, and obtain an overall better matching result.

The LWC implements a linear combination with computed weights:

    lwc(s1, t1) = w_0 * matcher_0(s1, t1) + ... + w_n * matcher_n(s1, t1)

The weights are computed by various quality metrics.

## Quality Metrics

[Quality metrics](https://github.com/agreementmaker/agreementmaker/blob/master/AgreementMaker-OSGi/AgreementMaker-Core/src/am/app/mappingEngine/qualityEvaluation/QualityMetricRegistry.java#L37) can be categorized by their granularity:
* global metrics - compute one quality value for all the results of a matcher
* local metrics - compute one quality value for each concept pair (s, t) result of a matcher

### Local Confidence Quality

The [local confidence quality metric](https://github.com/agreementmaker/agreementmaker/blob/master/AgreementMaker-OSGi/AgreementMaker-Core/src/am/app/mappingEngine/qualityEvaluation/metrics/LocalConfidenceQuality.java) is based on the heuristic that a matcher that is very confident about matching specific concept should weigh more than matchers which are not as confident.  Confidence is defined as an operation on the similarity matrix computed by a matcher:

    Confidence(s, t) = avg(Selected(SimilaritySet(s, t))) - avg(NotSelected(SimilaritySet(s, t)))
    
#### Example

Given a similarity matrix `Matrix` computed by a sample matcher:

         t0    t1    t2    t3
        ----- ----- ----- -----
    s0 | 0.5 | 0.1 | 0.0 | 0.1 |
    s1 | 0.0 | 0.9 | 0.0 | 0.0 |
    s2 | 0.5 | 0.5 | 0.5 | 0.1 |
    s3 | 0.0 | 0.0 | 0.4 | 0.1 |
    s4 | 1.0 | 0.0 | 0.3 | 0.1 |
        ----- ----- ----- -----

To compute `Confidence(s2, t2)` we first need to compute `SimilaritySet(s2, t2)`:

    if(maxSourceRelations > maxTargetRelations)
    then SimSet = SimilaritySet(s2, t2) = Matrix.getCol(t2)
    else SimSet = SimilaritySet(s2, t2) = Matrix.getRow(s2)

By default, only one concept is selected and the rest are not selected:

    Selected(s2, t2) = Max(SimSet) = [ 0.5 ]
    NotSelected(s2, t2) = Inverse(Selected(s2, t2)) = [ 0.5, 0.5, 0.1 ]

Next, we compute the average of the sets:

    avg(Selected(s2, t2)) = 0.5
    avg(NotSelected(s2, t2)) = 0.366...

Finally, the confidence:

    Confidence(s2, t2) = 0.5 - 0.366... = 0.133...

More examples are shown in the [LocalConfidenceQualityTest](https://github.com/agreementmaker/agreementmaker/blob/master/AgreementMaker-OSGi/AgreementMaker-Core/test/am/app/mappingEngine/qualityEvaluation/metrics/LocalConfidenceQualityTest.java#L19).
