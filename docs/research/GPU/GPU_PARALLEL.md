# An introduction to the CPU and GPU design philosophies

## Design phylosophy of the GPU

The GPU was originally made to treat a massive amount of floating point calculations per video frame to sustain a playable frametime, well that has pushed the GPU vendors to look for ways to maximize on chip space and power for floating point units, well they figured to use a throughtput design, the design would allow for less complex logic units, that would result in multiple after effects, lower power demand , higher latency and lower on chip size, 

# Architecure of a modern CUDA capable GPU

The GPU is organized into an array of highly threaded streaming multiprocessors (SM)

A number of SMs make-up a building block which can vary from an architecture to another

Each SM has a number of mini