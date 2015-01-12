## PDSymptoms
The described framework can also be used as a \gls{ml} and \gls{ai} toolkit for recognition of patterns in time series. Such applications include recognizing \gls{pd} symptoms and decision support system for \gls{pd} care givers / doctors.

Here modules can be utilized to perform preprocessing of raw sensory data as well as recognition of symptoms such a tremor or dyskinesia. Some examples for such modules are described in the appendix (see \refc{modules}). Related techniques can also be found in ``\nameref{chap:a}'' (see \refc{a}).


## AutoForex
Autonomous trading systems and financial data analysis systems typically utilize time series data on foreign exchange currencies, bonds, stocks, etc. Their goal is to optimize trading strategies in order to maximize profit returns and / or minimize losses (ideas for such systems can be found in \cite{morris2006,Murphy2000}). These systems provide a set of rules, which can be utilized to predict future movement of some financial instrument with a certain probability and confidence. Such a system can also be realized with the framework described in this chapter.

Some modules can be utilized to read financial data (i.e. from file, network, etc.), which can then be resampled and processed to evaluate trading strategies. Alternatively, it can also be used to predict future price changes and trigger automatic trading actions.


## Analysis of a Fast-Paced Multiplayer Game
Another application of the framework could be the systematic analysis of network traffic. Here the framework can be employed to analyze network traffic. The framework is not only able to perform passive analysis, but can also be utilized to reproduce (parts of) network traffic or manipulate traffic as it is being processed. The overall idea would be to create an input / output module for the corresponding type of network traffic (i.e. UDP, TCP, etc.). Each data packet can then be passed as regular input value through the framework. Once that is possible, succeeding modules can analyze and manipulate the information in each data packet. In the end, the (possibly modified) data packet is sent to the intended recipient. This mechanism can be utilized for network traffic from and to a game client.


## Quality Control of OpenStreetMap-Data
The developed framework can also be utilized on large-scale datasets. Within the category resides \gls{osm} data from the entire planet. The data contains, among many other things, all recorded streets, intersections, parks, houses. Here the framework can be used to read / parse the various \gls{osm} data formats, analyze and transform the data as well as write it again. An exemplary application could analyze \gls{osm} nodes and paths for an overall quality assessment on the utilized key-value pairs.