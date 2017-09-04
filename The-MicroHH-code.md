# Introduction
The MicroHH code uses advanced C++ that can be quite intimidating at first to scientists with little experience in C++. This document will help you understand the logic behind the code better.

# A typical MicroHH class
## The header file
```cpp line-numbers
#ifndef ADVEC
#define ADVEC

#include <string>

class Master;
class Input;
template<typename> class Grid;
template<typename> class Fields;

/**
 * Base class for the advection scheme. This class is abstract and only
 * derived classes can be instantiated. Derived classes are
 * implemented that handle different advection schemes.
 */
template<typename TF>
class Advec
{
    public:
        Advec(Master&, Grid<TF>&, Fields<TF>&, Input&); ///< Constructor of the advection class.
        virtual ~Advec(); ///< Destructor of the advection class.

        static std::shared_ptr<Advec> factory(Master&, Grid<TF>&, Fields<TF>&, Input&, const std::string); ///< Factory function for advection class generation.

        std::string get_switch();

        // Pure virtual functions that have to be implemented in derived class.
        virtual void exec() = 0; ///< Execute the advection scheme.
        virtual unsigned long get_time_limit(unsigned long, double) = 0; ///< Get the maximum time step imposed by advection scheme
        virtual double get_cfl(double) = 0; ///< Retrieve the CFL number.

    protected:
        Master& master; ///< Reference to master class.
        Grid<TF>& grid; ///< Reference to grid class.
        Fields<TF>& fields; ///< Pointer to fields class.

        double cflmax; ///< Maximum allowed value for the CFL criterion.
        static const double cflmin; ///< Minimum value for CFL used to avoid overflows.

        std::string swadvec;
};
#endif
```

The header is contained between the preprocessor statements
```cpp
#ifndef ADVEC
#define ADVEC
// Code goes here...
#endif
```
These statements ensure that the header is loaded only once (it could happen that a file includes the same header twice as headers sometimes also include headers). The first time the header file is included, the precompiler variable `ADVEC` is not defined. Statement `#ifndef ADVEC` (*is-not-defined*) evaluates to `true`, thus we enter into the statement. Subsequently, `#define ADVEC` ensures that the next time the header is included `#ifndef ADVEC` evaluates to `false`.