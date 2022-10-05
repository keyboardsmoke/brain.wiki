I thought since I'm getting into the habit of documenting my projects, I ought to share my thoughts on how I think neural designs can work in my first project, based on a few things... existing design, concepts of regression, ideas from people all over the place, the natural world

## Gene
>My goal is creating a genetic algorithm, many genetic algorithms mutate very very quickly, if you want something closer to reality you probably should create something that is only able to mutate new features a small percentage of the time and do some kind of error correction, like DNA I guess? Many genes don't do crap. Sometimes, sometimes, sometimes an error will occur unchecked, and a ton of these errors may eventually lead to something unique.

This is sort of in development. I have error correction to simulate DNA, basically an 8 byte hash I was planning to use so that it had a chance to collide. Issue is, the chance is _extremely_ small, and if I want to see them develop quickly at all, I simply cannot be waiting that long...

## Genome
>Genome is the roadmap to creating the entity. Entity is full of sensors, brain, and actions. 

Basically, there's much more to the entity than the "neural entity". The sensors will feed into sensor neurons, the brain will process with neurons, the actions will be what the outputs will effect... You can think of this as entity generator input data, essentially, and it will change with mutation over time

## Neuron

## SensoryNeuron
>Sensory neurons are sensitive to various non-neural stimuli. There are sensory neurons in the skin, muscles, joints, and organs that indicate pressure, temperature, and pain. There are more specialized neurons in the nose and tongue that are sensitive to the molecular shapes we perceive as tastes and smells. Neurons in the inner ear are sensitive to vibration, and provide us with information about sound. And the rods and cones of the retina are sensitive to light, and allow us to see.

Basically, inputs

## MotorNeuron
>Motor neurons are able to stimulate muscle cells throughout the body, including the muscles of the heart, diaphragm, intestines, bladder, and glands.

Basically, outputs. The outputs will not be known by the nn, but they don't have to be since it is results driven

## InterNeuron
Interneurons are the neurons that provide connections between sensory and motor neurons, as well as between themselves.
The neurons of the central nervous system, including the brain, are all interneurons.
