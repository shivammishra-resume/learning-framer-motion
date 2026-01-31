Learning framer motion animation

-- Notes for my reference

install Framer Motion - 'npm i motion'

import { motion } from 'motion/react'

motion.div
initial
    x
    y
animate
    x
    y
    rotate
transition
    duration
    delay
drag
whileDrag
    scale
dragConstraints
    left
    right
    top
    bottom
dragDirectionLock='true'

useScroll
ex:    const scrollYProgress = useScroll().scrollYProgress
       style={{
        scaleX: scrollYProgress
      }}