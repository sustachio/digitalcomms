# digitalcomms

Independent studies into digital communications based on content from `Digital Communications: Fundamentals and Applications` by Bernard Sklar and Fredric J. Harris and [`Soundcard OFDM`](https://dspillustrations.com/pages/pages/courses/course_OFDM/Welcome_HandsOnOFDM.html) using two knockoff PlutoSDRs.

I have currently experimented with time synchronization, frequency synchronization, and channel estimation through recreating Orthogonal Frequency Division Multiplexing (OFDM) from scratch. I hope to refine my implementation of OFDM by adding comb-type pilots and better time synchronization across multiple frames. Once I have done that, I plan to move into implementing error correction schemes such as a Viterbi decoder and belief propagation.

All code written by hand as I'm doing this for the sake of learning.

# Image Gallery

![OFDM](./images/OFDMChannel1.png)

First successful reception of 4-QAM OFDM (see `I/Q Constellation`) with basic block-type channel estimation (see `Channel Estimation`). Using 600 subcarriers and 5 OFDM data symbols. 

In the `Frame I/Q` you can see the frame split up into the Schmidl and Cox synchronization header, a sine wave symbol for coarse frequency synchronization, an OFDM symbol with known carriers for block-type synchronization, and the 5 data data symbols. 

This frame contains 6000 bits of data, at the tested sample rate of 1MS/s, would be transmitted in ~9ms. Theoretically, this would give a data rate of ~80kB/s. This could be easily boosted with higher sample rates, more data symbols per frame, and a higher order of QAM modulation.

![CFO Sync](./images/coarseCFO.png)

Coarse+fine frequency sync to correct for any frequency offsets between the transmitter and reciever.

- Coarse: A known tone is used to estimate frequency offset between a transmitter and receiver to within `±fs/N` Hz where `fs` is the sample frequency and `N` is the number of samples used in the Schmidl and Cox preamble
- Fine: The phase offset between each half of the Schmidl and Cox preamble is used for determining a more precise frequency offset

As seen in the `CFO Coarse Bin Estimate` graph which shows the result of an FFT on the known-tone symbol, the frequency bin containing the tone (which we need to determine for coarse offset) can be seen at the peak of this calculation. NumPy's least-squares `np.polyfit` function is used to fit a parabola to this data and the vertex is assumed to be the frequency of the received tone. This is then rounded to the nearest bin, and, along with fine frequency offset from the Schmidl and Cox preamble, the data symbols are multiplied by a phaser rotating at the estimated frequency offset in the opposite direction to undo the frequency offset.

I initially planned to just use the fine correction but quickly realized it would not work if the phase was off by more than `pi` radians in between the two halves of the Schmidl and Cox preamble as this would just be detected as a lower frequency offset which led me to develop the method around the known-tone symbol for coarse correction. I hope to incorporate this symbol into the single preamble symbol later to save space in transmission.

The offset between my two PlutoSDR knockoffs was measured to be ~`17kHz` somewhat consistently.

![Time Sync](./images/timesync.png)

Time synchronization using a Schmidl and Cox preamble. This allows the start of frames to be detected in a large set of received samples. A nice description of the method can be found [here](https://dspillustrations.com/pages/pages/courses/course_OFDM/html/04%20-%20Schmidl-Cox%20for%20Time%20Synchronization.html). In this image I transmitted and received a frame containing the metric and a sine wave. The `I/Q Constellation` appears to be a circle as there is an uncorrected frequency offset between the transmitter and receiver resulted in the resulting phasor of the sine wave being constantly rotated at this offset frequncy.
