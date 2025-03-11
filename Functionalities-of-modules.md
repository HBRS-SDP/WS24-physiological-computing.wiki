# Processing

#### `biquadratic.cpp`

This file implements a **Biquadratic filter** for signal processing. It updates filter coefficients dynamically based on the center frequency and applies a bilinear transformation to process input signals, helping remove noise or extract relevant frequency components.

#### `butterworthBandNoch.cpp`

This file implements a **Butterworth Band-Noch filter**, which removes a specific frequency range from a signal while preserving others.

#### `butterworthBandPass.cpp`

This file implements a **Butterworth Band-Pass filter**, allowing only a specific frequency range to pass while reducing frequencies outside this range.

#### `butterworthHighPass.cpp`

This file implements a **Butterworth High-Pass filter**, which removes low-frequency components while preserving higher frequencies.

#### `butterworthLowPass.cpp`

This file implements a **Butterworth Low-Pass filter**, which removes high-frequency noise while retaining lower-frequency components.

#### `hilbertTransform.cpp`

This file implements the **Hilbert Transform**, which is crucial in physiological computing for extracting the analytic signal from raw physiological data.

#### `spectrogram.cpp`

This file applies a **short-time Fourier transform (STFT)**, using the Hamming window to extract time-frequency representations from input signals.

# Social

#### `robotInterface.cpp`

This file implements the **RobotInterface**, a class that provides a common interface for controlling a social robot in human-robot interaction.

# Stream

#### `csvStreamer.cpp`

#### `lslStreamer.cpp`

#### `rosStreamer.cpp`

#### `streamerInterface.cpp`

#### `yarpStreamer.cpp`

# Factory

#### `streamerFactory.cpp`