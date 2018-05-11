# Basic Usage

### Creating a default identifier:
```>>> pynoid.mint()

'.shrt.09'```

With no parameters, pynoid creates a short-term identifier.  

### Passing a scheme, template, and NAA:
``` >>> pynoid.mint(template='zek', scheme="ark:", naa="27712")

'ark:27712/.shrt.k2'
```

# Resources
* John Kunze's documentation on the original NOID minter/resolver: [http://search.cpan.org/~jak/Noid-0.424/noid](http://search.cpan.org/~jak/Noid-0.424/noid)
* High-level overview of NOID: [https://confluence.ucop.edu/display/Curation/NOID](https://confluence.ucop.edu/display/Curation/NOID)