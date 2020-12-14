## Processor Overview

Within every motherboard is a chip called a processor (also known as the central processing unit (CPU) or microprocessor), which determines the power of the computer. The processor is responsible for executing things such as instructions, calculations, and coordinates input/output operations. INTEL and AMD are the main manufacturers of desktop and laptop processors. A motherboard accepts the processors of one or more specific manufacturers (note: a motherboard that accepts an Intel processor will not support AMD processors).

## Processor Basics

Processor speeds are measured in gigahertz (GHz). Hertz is a measurement of cycles per second. The majority of the processors run at a speed near 5 GHz. 

A processor's register size is the number of bits the processor can process at one time. The majority of the CPUs have register sizes of 64 or 128 bits.

### Buses

Processors operate on 1s and 0s. The 1s and 0s must travel from one place to another inside the processor, as well as outside to other chips. To move the 1s and 0s around, electronic lines called a bus are used. The electronic lines inside the CPU are known as the internal data bus or system bus.

For a CPU to communicate with devices in the outside world, such as a printer, the 1s and 0s travel on the external data bus. The external data bus connects the processor to adapters, the keyboard, the mouse, the hard drive, and other devices. An external data bus is also known as an external data path. 

### Alus

A processor has a special component called the arithmetic logic unit (ALU), which does all the calculations and comparison logic that the computer needs.

### Processing Data

The way in which computers process data is by different combinations of eight 1s and 0s. For example, the letter D is 010000100, and the letter E is 010000101.

### Pipelines

Processors have multiple pipelines (separate internal buses) that operate simultaneously. An example of how pipelines work is to interpret it as a fast-food restaurant. In the restaurant, assume that there are five steps (and one employee per step) involved in making a burger and giving it to the customer. First, (1) take the order and input it into the computer system; (2) brown the buns and cook the burgers; (3) add the condiments to the buns and burgers; (4) wrap the burgers, add fries, and insert them into the bag; and then (5) take the customer’s money and give the bag to the customer. Keep in mind that the person taking the customer’s order and inputting the order can serve another customer when he or she has completed this task for the first customer. 

The same is true for each other person along the line. To make this burger process go faster, you could (1) Make your employees work faster; (2) break the tasks into smaller tasks (such as seven steps instead of five and include seven people in the process); or (3) have more lines of people doing exactly the same process tasks. 

Making the employees work faster is essentially the same as increasing the CPU clock speed. Breaking the tasks into smaller tasks is the same as changing the structure of the CPU pipeline. 

A 32- or 64-bit CPU can have separate paths, each of which handles 32 or 64 bits. For example, if a processor has two pipelines, the Dear Mom letter can be in one pipeline, while a photo upload using a different application can be in the other pipeline.

A processor might have 12 pipelines for integers and 17 pipelines for floating-point numbers. (A floating-point number is a number that can include a decimal point.) Other processors contain anywhere from 20- to 31-stage pipelines. It hasn't yet been confirmed as to whether a longer pipeline actually improves computer performance.

## Cache

An easy way of understanding how cache works here's an example: Imagine you run a pizza business that does delivery. The pizza business in your town is pretty cut-throat and delivery times are crucial. The pizza company with the best delivery times generally gets the most repeat customers. Deliver too slow, and you'll go out of business.

You open your new pizza business with you making the pizzas and you've got one delivery driver. You get an order for a Hawaiian pizza to be delivered near the university. You make it as fast as you can and send your delivery driver out there.

While he's out, you get another order: Another Hawaiian, again by the university. You make the pizza, wait for your delivery driver to get back, and send him back out to the university.

This keeps happening. You do have other deliveries, but a lot of them are the same: Hawaiian pizza, near the university.

So the next time you get delivery for a pizza for the university, you makeup four extra Hawaiian pizzas and give them to your driver. After he leaves you to get another order for two Hawaiian pizzas near the university. "Sure thing!" you say, "It'll be right there!" and then you call your driver tell him the new address and tell him to deliver some of those extra pizzas. And before he can even deliver those two, you take another order for another one.. and a bit later for another one.

Because your driver is already near the university and has the extra pizzas, those customers are getting their pizza's fast. In fact, it's almost impossibly fast. He's at their door almost as soon as they hang up the phone. You're the fastest pizza delivery in town by far (Credit to Reddit user "why-the").

It looks at what people are 'ordering' from a web page and prepares it before they even ask for it. Then instead of asking the webserver to prepare and send another web page, it just sends a copy of the cached version making web pages appear faster. There are of course exceptions though.

## Clocking

The motherboard generates what's known as a clock signal which is used to control the transfer of 1s and 0s to and from the processor.

## Graphics Processing Unit (GPU)

People who want better video performance tend to buy a separate video adapter that contains a GPU. Intel and AMD have GPU within the CPU on some of their processor models.

Integrated GPU makes it so an external video card with a GPU is not required, and the graphical data is processed quickly with reduced power consumption. The majority of CPUs contain multicore processors, and GPUs contain hundreds of smaller core processors.

General-purpose GPUs tend to increase system performance in other aspects besides graphic performance.

Integrated GPUs can either share part of the motherboard RAM with the rest of the system or have a separate block of memory dedicated for video. Integrated GPUs can have their own cache memory or share it with the CPU. 

## Processor Cooling

Intel and AMD have technologies that reduce processor energy consumption (and heat) by turning off unused parts of the processor or slowing down the processor when it starts to overheat. Majority of the systems use one or more of the methods listed below to cool things down:

* Heat sink: 

A heat sink is a block of metal (usually aluminum or copper), metal bars, or metal fins that attach to the top of the processor or other motherboard components. Heat from the processor is transferred to the heat sink and then blown away by the air flow throughout the computer case.

* Fan:

Fans can be attached to the processor, beside the processor, and in the case.

* Thermal paste or thermal pad:

Thermal paste, compound, or grease can be applied to the top of a processor before a heat sink is attached. Some heat sinks and fans have thermal paste pre-applied. A thermal pad provides uniform heat dispersion and lies between the processor and the heat sink.

* Liquid cooling:

The liquid is circulated through the system, including through a heat sink that is mounted on the CPU. The heat from the processor is transferred to the cooler liquid. The now-hot liquid is transported to the back of the system, converted to heat, and released outside the case. CPU temperature remains constant, no matter the usage. Some systems require the liquid to be periodically refilled.

* Phase-change cooling (vapor cooling):

This expensive option uses a technique similar to a refrigerator: A gas is converted to a liquid that is converted back to gas.

* Heat pipe:

A heat pipe is a metal tube used to transfer heat away from an electronic component.

* Passive cooling

Passive cooling involves no fans, so a heat sink that does not have a fan attached is known as a passive heat sink.

## Chipsets

The principal chips on the motherboard that works in conjunction with the processor are known collectively as a chipset. Chipsets allow certain features on the computer. For example, chipsets control the maximum amount of motherboard memory, the type of RAM chips, the number and type of USB ports, the motherboard’s capacity for two or more CPUs, and whether the motherboard supports the latest version of PCIe.

Chipsets are normally hard to spot as they're soldered to the motherboard and commonly covered with a heat sink.

## Proper Handling of the CPU

* (IMPORTANT): Always hold the CPU by the edges to avoid bending or touching the pins underneath. Do not touch the CPU until you are ready to install it in the socket.