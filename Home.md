# DASI Phase 2 Build-Out

This is the second phase of DASI (Distributed Array of Small Instruments). Originally conceived by Dr Nathaniel Frissell of the [University of Scranton](https://www.scranton.edu/) , it started in 2019. It was a proof of concept which included:

   * Building about 30 small software-defined receivers. These use a [Raspberry Pi 4](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) (microcomputer) paired with a simple radio designed by [Case Western Reserve University](https://case.edu/) . These are to be strategically located to cover areas not currently covered, including Antarctica.
   * A magnetometer designed by [TAPR](https://tapr.org/) , also controlled by a Raspberry Pi.
   * A [web site](https://pswsnetwork.eng.ua.edu/) and data storage facility built and operated by the University of Alabama.
    The receivers monitor the frequency of [WWV](https://www.nist.gov/pml/time-and-frequency-division/time-distribution/radio-station-wwv#:~:text=NIST%20radio%20station%20WWV%20broadcasts%20time#:~:text=NIST%20radio%20station%20WWV%20broadcasts%20time) , which is a US government radio station that broadcasts an atomically-controlled set of frequencies. Since the transmitted signal is very stable, any variations in frequency are due to Doppler shift caused by movement of the ionosphere between the transmitter and the receiver.
   * The receivers and magnetometers daily upload the previous day's collected data, called an Observation, to the web site. The web site provides a convenient way for users (both data collectors and interested scientists) to see what data has been uploaded as well as summary plots visualizing the data.

Phase 1 was successful and the [National Science Foundation](https://www.nsf.gov/) , which funded it, determined to fund a second "build-out" phase, which is this project.

Phase 2 aims to add more receivers to enable better resolution in data analysis, as well as to add several methods for data analysis and a variety of other capabilities. Importantly, the servers will be upgraded to handle more users, all of who are anticipated to greatly increase the amount of data being collected.