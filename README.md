# Pokémon Battle System

A Pokémon battle simulation system developed in C, featuring custom data structures and manual memory management.

## Project Overview

The system reads Pokémon details from an input file, creates Pokémon objects, and organizes them by type. Each type is represented by a Max Heap that stores Pokémon according to their strength, while the heaps are managed through a Linked List.

Users can create and remove Pokémon, view existing Pokémon, and initiate battles. During a battle, the system evaluates the strongest Pokémon from each category and selects the most suitable opponent for the Pokémon defined by the user. The battle results are then displayed.

## Key Features

- Custom implementation of Max Heap and Linked List.
- Generic data structures using function pointers.
- Efficient insertion, removal, and retrieval of Pokémon.
- Opponent selection based on battle-specific strength calculations.
- Dynamic memory allocation and manual memory management.
- Modular design using Abstract Data Types (ADTs).

## Technologies and Concepts

- C
- Data Structures and Algorithms
- Generic Programming
- Function Pointers
- Memory Management
- Abstract Data Types (ADTs)
- Time Complexity Analysis

All core data structures and battle logic were implemented from scratch.
