---
layout: project
title: Heat transfer
description: Heat transfer problems on heat sink and lump capacitance method
technologies: [Hand calculations]
image: /assets/images/3240_heat_sink.png
---

These problems cover the critical topics of heat dissipation effectiveness in heat sinks and time-dependent behavior in transient heat transfer. The first problem begins with an analysis of an individual pin fin's effectiveness, efficiency, and thermal resistance. Comparing different analytical methods helped me understand the accuracy of engineering approximations based on tip conditions. The problem then expanded to calculating the efficiency of a $5 \times 5$ array, where I analyzed heat dissipation through finned versus unfinned surfaces. This provided insight into how switching to an array impacts overall efficiency and demonstrated that significantly more heat is dissipated through the fins than the base. By adding the mounting components to the problem and using a thermal resistance network with  contact and conduction resistance, I calculated a temperature reduction of over 80°C compared to a flat surface. This highlights how increasing surface area drastically reduces thermal resistance, providing a realistic view of how heat sinks prevent components like thin-film heaters from reaching harmful temperatures.
The second problem focuses on a wire submerged in oil, where the balance between internal Joule heating and external convection determines the steady-state temperature. By deriving a temperature expression, I gained a deeper understanding of the lumped capacitance method and how properties like density, specific heat, and the convection coefficient define the system's time constant. Calculating the Biot number was essential to validate this method, representing the ratio of internal conduction resistance to external convection resistance. Comparing the steady-state results to the transient exponential decay emphasizes that reaching thermal equilibrium is not instantaneous. These concepts are vital for managing the initial startup of electronic components or responding to thermal disturbances. Overall, these problems successfully demonstrate how to apply heat transfer theory to real world situations.


![Heat Sink Problem]({{ "/assets/images/3240_ps1.png" | relative_url }}){:width="600px"}
Figure 1: Heat Transfer Problems
![Heat Sink Problem]({{ "/assets/images/3240_ps2.png" | relative_url }}){:width="600px"}
Figure 2: Heat Transfer Problems
![Heat Transfer Question 1 Answers]({{ "/assets/images/3240_answer1.png" | relative_url }}){:width="600px"}
Figure 3: Heat Transfer Question 1 Answers
![Heat Transfer Question 1 Answers]({{ "/assets/images/3240_answer2.png" | relative_url }}){:width="600px"}
Figure 4: Heat Transfer Question 1 Answers
![Heat Transfer Question 1 Answers]({{ "/assets/images/3240_answer3.png" | relative_url }}){:width="600px"}
Figure 5: Heat Transfer Question 1 Answers
![Heat Transfer Question 2 Answers]({{ "/assets/images/3240_answer4.png" | relative_url }}){:width="600px"}
Figure 6: Heat Transfer Question 1 Answers
![Heat Transfer Question 1 Answers]({{ "/assets/images/3240_answer5.png" | relative_url }}){:width="600px"}
Figure 7: Heat Transfer Question 2 Answers



