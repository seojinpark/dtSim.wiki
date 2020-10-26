Project plan
	• Goal: accurate but fast prediction of training iteration
		○ Detailed task graph
			§ Allow different communication optimizations, such as different all-reduce algorithms
			§ Heterogeneous cluster in terms of GPU & network
		○ Detailed network estimation (key: latency consideration)
			§ Network architecture & contention
			§ Accurate modeling of latency: message cost, etc.
			§ All-to-all inefficiencies; e.g., all-reduce bandwidth drop.
		○ Fine grain compute cost estimation (key: fine grain split cost)
			§ Batch split by operator: done by Brian & Joud?
			§ Filter split?
			§ Combination of filter & batch split to further reduce the cost?
	• Benchmark system 
		○ Auto parse Pipedream and Flexflow's parallelization strategy to predict the iteration time.
		○ Compare cost with FlexFlow runtime.
	• Applications
		○ FlexFlow's MCMC.
		○ Network infra cost optimizer / heterogeneous network device placement.
		○ Comparing different group comm algorithms on heterogeneous network.
		○ Computing the absolute minimum iteration time with unlimited nodes.
		
TODO / Action plan
	• Network cost estimation
		○ Build a network profiling tool for all-reduce & p2p. (target AWS?)
			§ Capture p2p bandwidth and latency cost by message size.
			§ Capture 1-to-many SW message cost.
			§ Capture network bottleneck; e.g., PCI-E, switch, host.
			§ Needs Shenango for multi-GPU hosts?
			§ On a network graph, figure out the necessary profiling.
		○ Implement different group communication on task simulator.
			§ Various all-reduce algorithms
			§ Compare the result with raw NVCC, pytorch. (may have different SW latency or message overhead)
			§ Question: need to implement different profilers for each framework?
	• Compute cost estimation
		○ Question: would the model work for filter/channel split too?
		○ Test on other DNNs.
	• Benchmark
		○ Run FlexFlow as a baseline?
		○ Implement FlexFlow parser.