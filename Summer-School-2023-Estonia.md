# Welcome to the Tutorial in practical SLAM for the Estonian Summer School 2023

## General Resources

* Our Research Centre L-CAS: https://lcas.lincoln.ac.uk 
  * Current job offers at https://lcas.lincoln.ac.uk/wp/opportunities/
* Domain-independent Fast Downward planner
  * Planner website: https://www.fast-downward.org/
  * Web App for simple planning tasks: https://lcas.lincoln.ac.uk/fast-downward/
* Some relevant publications mentioned and referred to (see https://lcas.lincoln.ac.uk/wp/publications/ for more)
  * Z. Zhu, G. Das, and M. Hanheide, “Autonomous topological optimisation for multi-robot systems in logistics,” in The 38th acm/sigapp symposium on applied computing, 2023, p. 791–799. [doi:10.1145/3555776.3577666](http://dx.doi.org/10.1145/3555776.3577666)
  * M. Hanheide, M. Göbelbecker, G. S. Horn, A. Pronobis, K. Sjöö, A. Aydemir, P. Jensfelt, C. Gretton, R. Dearden, M. Janicek, H. Zender, G. Kruijff, N. Hawes, and J. L. Wyatt, “Robot task planning and explanation in open and uncertain worlds,” Artificial intelligence, vol. 247, p. 119–150, 2017. [doi:10.1016/j.artint.2015.08.008](http://dx.doi.org/10.1016/j.artint.2015.08.008)
  * C. Dondrup and M. Hanheide, “Qualitative constraints for human-aware robot navigation using velocity costmaps,” in 2016 25th ieee international symposium on robot and human interactive communication (ro-man), 2016, p. 586–592. [doi:10.1109/ROMAN.2016.7745177](http://dx.doi.org/10.1109/ROMAN.2016.7745177)
  * P. Fentanes, T. Krajnik, M. Hanheide, and T. Duckett, “Persistent localization and life-long mapping in changing environments using the frequency map enhancement,” in Ieee/rsj international conference on intelligent robots ans systems (iros), 2016. [doi:10.1109/IROS.2016.7759671](http://dx.doi.org/10.1109/IROS.2016.7759671)
  * M. Hanheide, D. Hebesberger, and T. Krajnik, “The when, where, and how: an adaptive robotic info-terminal for care home residents ? a long-term study,” in Int. conf. on human-robot interaction (hri), Vienna, 2017. [doi:10.1145/2909824.3020228](http://dx.doi.org/10.1145/2909824.3020228)
  * N. Hawes, C. Burbridge, F. Jovan, L. Kunze, B. Lacerda, L. Mudrova, J. Young, J. Wyatt, D. Hebesberger, T. Kortner, R. Ambrus, N. Bore, J. Folkesson, P. Jensfelt, L. Beyer, A. Hermans, B. Leibe, A. Aldoma, T. Faulhammer, M. Zillich, M. Vincze, E. Chinellato, M. Al-Omari, P. Duckworth, Y. Gatsoulis, D. C. Hogg, A. G. Cohn, C. Dondrup, J. P. Fentanes, T. Krajnik, J. M. Santos, T. Duckett, and M. Hanheide, “The strands project: long-term autonomy in everyday environments,” Ieee robotics & automation magazine, vol. 24, iss. 3, p. 146–156, 2017. [doi:10.1109/MRA.2016.2636359](http://dx.doi.org/10.1109/MRA.2016.2636359)
  * F. D. Duchetto, A. Kucukyilmaz, L. Iocchi, and M. Hanheide, “Don’t make the same mistakes again and again: learning local recovery policies for navigation from human demonstrations,” Ieee robotics and automation letters, vol. 3, iss. 4, p. 4084–4091, 2018. [doi:10.1109/LRA.2018.2861080](http://dx.doi.org/10.1109/LRA.2018.2861080)
  * F. D. Duchetto, P. Baxter, and M. Hanheide, “Lindsey the tour guide robot – usage patterns in a museum long-term deployment,” in International conference on robot & human interactive communication (ro-man), New Delhi, 2019. [doi:10.1109/RO-MAN46459.2019.8956329](http://dx.doi.org/10.1109/RO-MAN46459.2019.8956329)
  * F. D. Duchetto, P. Baxter, and M. Hanheide, “Are you still with me? continuous engagement assessment from a robot’s point of view,” Frontiers in robotics and ai, vol. 7, iss. 116, 2020. [doi:10.3389/frobt.2020.00116](http://dx.doi.org/10.3389/frobt.2020.00116)
  * I. Hroob, R. Polvara, S. M. Mellado, G. Cielniak, and M. Hanheide, “Benchmark of visual and 3d lidar slam systems in simulation environment for vineyards,” in Towards autonomous robotic systems conference (taros), 2021.
  * R. Polvara, S. M. Mellado, I. Hroob, G. Cielniak, and M. Hanheide, “Collection and evaluation of a long-term 4d agri-robotic dataset,” in Perception and navigation for autonomous robotics in unstructured and dynamic environments, 2022. [doi:10.5281/zenodo.7135175](http://dx.doi.org/10.5281/zenodo.7135175)
  * F. D. Duchetto and M. Hanheide, “Learning on the job: long-term behavioural adaptation in human-robot interactions,” Ieee robotics and automation letters, vol. 7, iss. 3, p. 6934–6941, 2022. [doi:10.1109/LRA.2022.3178807](http://dx.doi.org/10.1109/LRA.2022.3178807)
  * I. Hroob, S. M. Mellado, R. Polvara, G. Cielniak, and M. Hanheide, “S-net: end-to-end unsupervised learning of long-term 3d stable objects,” in 18th international conference on intelligent autonomous systems, 2023.
  * T. P. Kucner, M. Magnusson, S. Mghames, L. Palmieri, F. Verdoja, C. S. Swaminathan, T. Krajník, E. Schaffernicht, N. Bellotto, M. Hanheide, and A. J. Lilienthal, “Survey of maps of dynamics for mobile robots,” The international journal of robotics research (ijrr), 2023. [doi:10.1177/02783649231190428](http://dx.doi.org/10.1177/02783649231190428)

## Practical Robot Playground

In this session, you will use a simulation environment of a vineyard and experiment with various SLAM methods using different sensors to build robotic maps allowing robots to navigate in agricultural settings. The focus is very much on practical experience. The learning objectives mainly are:
* First hand experience of state of the art SLAM methods
* Practical use simulation of a robot in the field
* Awareness of the challenges of dynamic (growing) environments and outdoor terrains
* Different sensors utilised for map building in outdoor environments
* Appraise different map representations for memory and computational footprint and suitability

This involved installing Docker on your computer and "pulling" the prepared image. 

* [Setting up](Phenorob-2021-Setting-Up)
* [Activities](Phenorob-2021-Activities)