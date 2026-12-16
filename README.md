### [Knowledge Galaxy](https://github.com/vepharix/KnowledgeGalaxy)

I wanted a map of knowledge that looked like a night sky. Then I added more fields and everything blurred together.

I’m now trying to work out what it should mean for two fields to sit close together. Machine learning relies on linear algebra, for instance. How close should they be on the map? I’m testing the layout on a graph of 150 fields in a [3D viewer](https://github.com/vepharix/KnowledgeGalaxy#运行).

### [The first 48 hours in the ICU](https://github.com/vepharix/MachineLearingOfMedicine)

I used the first two days of ICU records to predict how much longer each patient would stay in the hospital. When I added up the predictions from the model I’d picked for individual patients, the total came up **25.6% short** on the test set.

[Experiment 6](https://github.com/vepharix/MachineLearingOfMedicine/tree/main/Experiments/06_remaining_length_of_stay) shows what changed when I picked a model for the group as a whole, and where it still missed the mark for patients with long stays.
