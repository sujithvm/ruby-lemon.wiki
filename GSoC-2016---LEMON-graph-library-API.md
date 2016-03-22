**Contact information**

*Name* : Sujith Vadakkepat

*Email* : sujithvm24@gmail.com

*Phone* : +91-7259281007

*GitHub* : [sujithvm](https://github.com/sujithvm)

*Freenode IRC nick* : sujithvm

*Location* : Bangalore, India 


**Why do you like Ruby, and why do you want to work on SciRuby?**

I was introduced to Ruby language only a few months ago. But when I was first exposed to Ruby, it was love at first sight. The expressive and intuitive nature of the language and warm welcoming community is simply amazing. 

My current final year research project titled *Graph theoretic models in Influence analysis* focuses on modelling and analyzing spread of information through a complex network and developing an optimal solution for spread control. I am currently using `networkx` graph library for Python. Hence I truly understand the need of an efficient graph library in any programming language especially for a quickly emerging language like Ruby as it takes away a huge workload from the programmers. There, lies my interest in developing this project `Lemon graph library` and working for a scientific programming community like `SciRuby` would be a great privilege. 

**What do you like about science and why? What area do you like best?**

I consider Science to be a logical way of understanding events around us, as it is backed by experiments and proofs and not on beliefs. The area in Science that I like the best is Physics as I am truly enthralled by its ability to explain wide range of events ranging from an atom to an entire universe.

**Describe your experience with the following: Ruby, C, C++, other languages.**

**Ruby** : Was introduced to this language about 6 months ago. Main experience in using Ruby lies in Rails framework.

**C/C++** : I have been coding in C/C++ especially as part of university curriculum for last 2.5 years and feel comfortable using it.  

**Java** : I have been using Java for last 5 years and I am most comfortable using this language. I have worked on numerous projects in Java and Android (using Java). 

**Python** : This is my primary language for most research work. I am currently using Python for my final year engineering project too.

**JavaScript** : I have about 6 months experience in JavaScript. Familiar with Node.js, Express.js and Angular.js. 

**Describe your educational background (school, degree plan, major, past degrees, research area, publications, etc.).**
I am a final year, undergraduate student majoring in Computer Science and Engineering at PES Institute of Technology, Bangalore, India. I am expecting to graduate and receive B.E (Bachelor of Engineering) degree in June 2016. 

My programming interests lie mainly in algorithms, data structures and application development domains. As mentioned earlier I am working on a graph theory based research project as part of my final year project for which extensive data is collected by mining various websites and scraping article information which is then validated by indexing, analyzing and visualizing the same. My aim now is to develop this into a paper which I can present and submit for peer-review and eventually publish.

Few of the project related courses I have taken are Algorithms, Data Structures, Discrete Mathematical Structures, Graph Theory and Combinatorics, Software Engineering, Software Testing and Mathematics - I, II, III, IV.

**Have you offered any pull requests for SciRuby or contributed in other ways? Please provide links, if possible. Past contributions are required, and must be in the form of code. Documentation contributions are also beneficial.**

Unfortunately I was introduced to SciRuby only recently and have not offered any pull requests. I am really looking forward to fix issues in next couple of days and shall update the same and hence meeting the requirements. 

**What other commitments do you have this summer aside from GSoC? What obstacles do you foresee this summer as far as contributing the full forty hours per week during the GSoC period?**

I will be working full time on this project and have no other planned activities or prior commitments. Hence, I feel I can meet the GSoC requirement of 40 hours per week during the GSoC period. In case of any emergency during which I won't be able to work, I will be notifying my mentor in advance.

**Are you planning any fun vacations this summer?**
I have no fun vacations planned for this summer.

**How many classes are you taking this summer?** 
I am planning to pursue my Masters degree and the University that I am expecting to join is likely to start in the last week of August. Hence, I will be able to spend complete summer doing this project.

**Do you have any other employment this summer?**
I do not have any other employment this summer. 

**Please talk a bit about any past GSoC projects in which you have participated. If you've done GSoC before, how could we reach your mentor(s)?**

*GSoC 2015 : International Neuroinformatics Coordinating Facility*

[*Project*](https://github.com/G-Node/nix-java) | [*Proposal*](https://www.google-melange.com/gsoc/project/details/google/gsoc2015/sujithv/5634387206995968) 

Java bindings for NIX (Neuroscience Information Exchange). NIX project aims to develop standardized data model and format for storage of scientific data such as (electrophysiology, microscopy, other domains of neuroscience ) in conjunction with their metadata. NIX project provides a convenient API to access and manage these data-sets enabling easy data exchange. The project aimed at the development of Java language bindings for NIX library modules which can aid scientists or developers in managing these scientific data-sets.
Project 

**Please propose a project you would like to work on. Successful proposals will require advanced planning, communication with the project administrators and mentors, and likely a _great deal_ of research on specific methods for achieving your project goals (e.g., what algorithms will you use? What frameworks?). A good place to start is the [Ideas Page](https://github.com/SciRuby/sciruby/wiki/Google-Summer-of-Code-2016-Ideas). You should also consider lurking on our IRC channel (#sciruby on FreeNode). Participation in listserv discussions is strongly recommended.**

**LEMON graph library API**

*Statement* : The LEMON C++ graph library (Library for Efficient Modeling and Optimization in Networks) is a good candidate as a Ruby binding because it has a clean C++ interface. It also provides a general MIP (Mixed Integer Programming) independent interface to various other free or commercial mathematical solvers (Glpk, Clp, CPLEX, Guroby, and so on). It is well maintained and its integration in the COIN-OR set of tools is a gauge of its quality. Such a binding would be a great advance for the operation research and combinatorial optimization Ruby community.

Project implementation ideas is as follows : 

1. **Binding tools**
	1. [*Ruby C API*](github.com/ruby/ruby/blob/trunk/doc/extension.rdoc)
		
		Ruby provides C API for making extensions. For interfacing C++ code we expose through `extern` after which the functions can be called from C. 

		Every Ruby type/class is a VALUE C type. VALUE is a just a uintptr_t C type, or void* to simplify things. Ruby C API also defines a bunch of handful macros and C constants defining standard Ruby objects.

		Commonly used macros are : 

		Data_Wrap_Struct(VALUE klass, void (*mark)(), void (*free)(), void *sval) ::

		  Wrap a C pointer into a Ruby object.  

		Data_Make_Struct(klass, type, mark, free, sval) ::

		  This macro allocates memory using malloc(), assigns it to the variable
		  sval, and returns the DATA encapsulating the pointer to memory region.

		Data_Get_Struct(data, type, sval) ::

		  This macro retrieves the pointer value from DATA, and assigns it to
		  the variable sval.
		
		```c++
		// Ruby
		#include <ruby.h>

		// Lemon
		#include <lemon/list_graph.h>

		using namespace lemon;

		static VALUE rb_cListDigraph;
		static VALUE rb_cListDigraphNode;

		// ListDigraph::Node

		static ListDigraphBase::Node* getListDigraphNode(VALUE self) {
			ListDigraphBase::Node* p;
			Data_Get_Struct(self, ListDigraphBase::Node, p); 
			return p;
		}

		// ListDigraph

		static void wrap_ListDigraph_free(ListDigraph* p) {  
			delete p;
		}

		static VALUE wrap_ListDigraph_alloc(VALUE self) {
			ListDigraph* ldg = new ListDigraph ;
			return Data_Wrap_Struct(self, NULL, wrap_ListDigraph_free, ldg);
		}

		static ListDigraph* getListDigraph(VALUE self) {
			ListDigraph* p;	
			Data_Get_Struct(self, ListDigraph, p); 
			return p;
		}

		static VALUE wrap_ListDigraph_initialize(VALUE self) {
			return self;
		}

		static VALUE wrap_ListDigraph_clear(VALUE self) {
			getListDigraph(self)->clear();	
			return self;
		}

		static VALUE wrap_ListDigraph_countNodes(VALUE self) {
			return INT2NUM( countNodes(*getListDigraph(self)) );
		}

		static VALUE wrap_ListDigraph_addNode(VALUE self) {
			ListDigraphBase::Node node = getListDigraph(self) -> addNode();
			return Data_Wrap_Struct(rb_cListDigraphNode, NULL, NULL, &node);
		}

		static VALUE wrap_ListDigraph_erase(VALUE self, VALUE node) {
			getListDigraph(self) -> erase(*getListDigraphNode(node));
			return self;
		}

		void register_list_graph(VALUE rb_mlemon) {
		  
			rb_cListDigraph = rb_define_class_under(rb_mlemon, "ListDigraph", rb_cObject);	
			rb_define_alloc_func(rb_cListDigraph, wrap_ListDigraph_alloc);
			rb_define_method(rb_cListDigraph, "initialize", RUBY_METHOD_FUNC(wrap_ListDigraph_initialize), 0);  
			rb_define_method(rb_cListDigraph, "clear", RUBY_METHOD_FUNC(wrap_ListDigraph_clear), 0);  
			rb_define_method(rb_cListDigraph, "add_node", RUBY_METHOD_FUNC(wrap_ListDigraph_addNode), 0); 
			rb_define_method(rb_cListDigraph, "erase_node", RUBY_METHOD_FUNC(wrap_ListDigraph_erase), 1);  
			rb_define_method(rb_cListDigraph, "node_count", RUBY_METHOD_FUNC(wrap_ListDigraph_countNodes), 0);  

			rb_cListDigraphNode = rb_define_class_under(rb_cListDigraph, "Node", rb_cObject);	
		        
		}
		```

		Sample extconf file used : extconf.rb

		```ruby
		require 'mkmf'

		have_library 'emon'

		create_makefile("ruby_lemon")
		```

		Demo code 
		- Project : [ruby-lemon-c-api](https://github.com/sujithvm/ruby-lemon-ext)

	2. [*Rice*](http://rice.rubyforge.org/)

		Rice is a C++ interface to Ruby's C API. It provides a type-safe and exception-safe interface in order to make embedding Ruby and writing Ruby extensions with C++ easier. It is similar to Boost.Python in many ways, but also attempts to provide an object-oriented interface to all of the Ruby C API.

		What Rice gives you:

		- A simple C++-based syntax for wrapping and defining classes
		- Automatic conversion of exceptions between C++ and Ruby
		- Smart pointers for handling garbage collection
		- Wrappers for most builtin types to simplify calling code

		Sample Rice binding for `list_graph.h` header present in Lemon library.

		```c++
		#include "_lemon_list_graph.h"

		// Rice
		#include <rice/Data_Type.hpp>
		#include <rice/Constructor.hpp>
		#include <rice/Class.hpp>

		// Lemon
		#include <lemon/core.h>
		#include <lemon/list_graph.h>

		using namespace lemon;
		using namespace Rice;

		namespace {
		    // ListGraph
		    int ListGraph_countNodes(ListGraph const & self) {
		    	return countNodes(self);
		    }
		    int ListGraph_countEdges(ListGraph const & self) {
		        return countEdges(self);
		    }
		    int ListGraph_countArcs(ListGraph const & self) {
		        return countArcs(self);
		    }		  
		}

		void register_list_graph(Rice::Module rb_mlemon) {

		    // lemon::ListGraph

		    // ListGraphBase
		    define_class_under< ListGraphBase >(rb_mlemon, "ListGraphBase")
		        .define_constructor(Constructor< ListGraphBase >());        
		    // ListGraphBase::Node
		    define_class_under< ListGraphBase::Node >(rb_mlemon, "Node")
		        .define_constructor(Constructor< ListGraphBase::Node >());
		    // ListGraphBase::Edge
		    define_class_under< ListGraphBase::Edge >(rb_mlemon, "Edge")
		        .define_constructor(Constructor< ListGraphBase::Edge >());
		    // ListGraphBase::Arc
		    define_class_under< ListGraphBase::Arc >(rb_mlemon, "Arc")
		        .define_constructor(Constructor< ListGraphBase::Arc >());
		    
		    
		    typedef void (ListGraph::*erase_lg_node)(ListGraphBase::Node);
		    typedef void (ListGraph::*erase_lg_edge)(ListGraphBase::Edge);
		   
		    define_class_under< ListGraph, ListGraphBase >(rb_mlemon, "ListGraph")    
		        .define_constructor(Constructor< ListGraph >())        
		        .define_method("add_node", &ListGraph::addNode)
		        .define_method("add_edge", &ListGraph::addEdge)
		        .define_method("erase_node", erase_lg_node(&ListGraph::erase))
		        .define_method("erase_edge", erase_lg_edge(&ListGraph::erase))
		        .define_method("change_u", &ListGraph::changeU)
		        .define_method("change_v", &ListGraph::changeV)
		        .define_method("clear", &ListGraph::clear)
		        .define_method("node_count", ListGraph_countNodes)
		        .define_method("edge_count", ListGraph_countEdges)
		        .define_method("arc_count", ListGraph_countArcs)
		        ;		   
		}

		```

		Sample extconf file used : extconf.rb

		```ruby
		require 'mkmf-rice'

		have_library 'emon'

		create_makefile("ruby_lemon")
		```

		Demo code 
		- Project : [ruby-lemon-rice](https://github.com/sujithvm/ruby-lemon)

	3. [*SWIG*](http://swig.org/)	

		SWIG is a software development tool that simplifies the task of interfacing different languages to C and C++ programs. To generate bindings using SWIG we need to generate an interface file using which we can expose the desired functions and features in the target library. 

		Sample interface file : lemon_math.i

		```c++
		%module lemon

		%{
		#include <lemon/math.h>
		%}

		%constant double E       = lemon::E;
		%constant double LOG2E   = lemon::LOG2E;
		%constant double LOG10E  = lemon::LOG10E;
		%constant double LN2     = lemon::LN2;
		%constant double LN10    = lemon::LN10;
		%constant double PI      = lemon::PI;
		%constant double PI_2    = lemon::PI_2;
		%constant double PI_4    = lemon::PI_4;
		%constant double SQRT2   = lemon::SQRT2;
		%constant double SQRT1_2 = lemon::SQRT1_2;

		double round(double r);
		```

		Generating bindings using SWIG for complex headers can be a difficult task. However developing a thin proxy class wrapper for the same simplifies the work greatly. 

		Thin wrapper sample : LDG.h

		```c++
		#include <lemon/list_graph.h>

		namespace lemon {
			class LDGNode {
				friend class LDG;
				private :
					ListDigraph::Node node;		
					LDGNode(const ListDigraph::Node & n) {
						node = n;
					}
			};

			class LDG {
				private :
					ListDigraph* graph;
				public :
					LDG() {
						graph = new ListDigraph;
					}

					~LDG() {
						delete graph;
					}

					void clear() {
						graph -> clear();
					}

					LDGNode add_node() {
						LDGNode* ldgn =	new LDGNode (graph -> addNode());				
						return *ldgn;		 	
					}

					void erase_node(LDGNode ldgn) {							
						return graph -> erase(ldgn.node);		 	
					}

					int node_count() {
						return countNodes(*graph);
					}			
			};
		}

		```

		Interface file : lemon_list_graph.i

		```c++
		%module lemon

		%{
		#include "LDG.h"
		%}

		%rename (ListDigraph) lemon::LDG;

		%include "LDG.h"
		```

		Main interface file : 
		```c++
		%module lemon

		%include "lemon_math.i"
		%include "lemon_list_graph.i"
		```

		The above SWIG bindings can be generated by running

		```bash
		$ swig -c++ -ruby -I/usr/local/include ext/lemon/lemon.i 
		$ rake compile
		```

		Demo code 
		- Project : [ruby-lemon-swig](https://github.com/sujithvm/ruby-lemon-swig)

2. **Compiling**

	`rake-compiler` is a set of rake tasks for automating extension building. Rake eases the process of making extensions by its 'rake/extensiontask'. If a proper project structure is followed, generating extensions requires only a few lines of code.

	Sample Rakefile to compile and test :

	```ruby
	require 'rake/extensiontask'

	Rake::ExtensionTask.new('ruby_lemon')

	require 'rake/testtask'

	Rake::TestTask.new do |t|
	  t.libs << "test"
	  t.test_files = FileList['test/test*.rb']
	  t.verbose = true
	end
	```

3. **Testing** 

	Extensive testing of the bindings generated is very much essential. Unit tests can be run after compilation of the extensions. 

	Sample unit tests :

	```ruby
	require "test/unit"
	require File.expand_path('../../lib/ruby_lemon', __FILE__)

	class TestListGraph < Test::Unit::TestCase

	  def test_nodes
	    graph = Lemon::ListGraph.new

	    n1, n2, n3 = graph.add_node(), graph.add_node(), graph.add_node()   

	    assert_equal(graph.node_count() , 3)

	    graph.clear()
	    assert_equal(graph.node_count(), 0)
	  end 

	  def test_edges
	    graph = Lemon::ListGraph.new

	    n1, n2, n3, n4 = graph.add_node(), graph.add_node(), graph.add_node(), graph.add_node()  
	    e1 = graph.add_edge(n1, n2)
	    e2 = graph.add_edge(n3, n4)
	    
	    assert_equal(graph.edge_count(), 2)

	    graph.erase_node(n3)
	    assert_equal(graph.edge_count(), 1)
	   end
	end
	```

	**RSpec** : can also be used to check the expected behavior of the bindings. 

4. **Documentation and examples**
`RDoc` can be used for documentation. Writing code snippets and other sample Ruby codes so as to aid users in
understanding and benefiting from the Ruby bindings.

5. **Bundler**
`Bundler` provides a consistent environment for Ruby projects by tracking and installing the exact gems and versions that are needed. It ensures that the gems you need are present in development, staging, and production.


**Please provide a specific timeline for your project from application period until pencils-down. What benchmarks will you set for yourself? The greater the detail on this question and the previous, the better.**

#### Community Bonding period 
  - Discussions with the mentor.
  - Build Lemon library.
  - Read documentation of the library.
  - Run sample codes and programs.
  - Read about the expected tools to be used. 

#### Week 1
  - Build bindings for few header classes using different binding tools namely Ruby C API, Rice and SWIG.
  - Check feasibility of binding tools and see if it suits the purpose required.

#### Week 2
  - Evaluate the different tools by bench marking the performance.
  - Finalize the binding tool to be used.

#### Week 3
  - Select most important header files eg. `<lemon/list_graph.h>` and start writing binding interface files.
  - Optimize, refactor and modify bindings to meet the Ruby requirements and coding standards.
  
#### Week 4
  - Build language bindings and Travis CI integration for Linux.
  - Test language bindings for mid term deliverables.

#### Week 5
  - Complete porting of other header files related to graphs such as BFS, DFS, path algorithms etc.
  - Test the language bindings generated.

#### Week 6 - Buffer
  - Documentation of the all functions and utilities.
  - Complete pending tasks.

#### Week 7
  - Write interface files and wrapping Linear programming and Mixed Integer Programming related headers
  - Write tests for the same.

#### Week 8
  - Write functions and utilities to make API look more Ruby like rather than a C++ API.
  - Optimize, refactor and add helper code.

#### Week 9
  - Build the library on Mac OS X platform using Travis and Windows platform using Appveyor. 
  - Validate if all dependencies are met and ensure successful build in all the platforms.

#### Week 10
  - Packaging this library as a gem.  
  - Check the installation of gem in different platforms.  

#### Week 11, 12 - Buffer
  - Cleaning up code base.
  - Add more tests. 
  - Sample codes. 
  - Other pending tasks.


**What is one long-term vision for something you'd like scientific software to be able to do.  Think big picture, not necessarily realistic in the short term.**

I dream of a time when scientists will have to worry only about the logic and not the implementation of a solution. He/She does not have to worry about low-level implementation details, memory availability (infinite memory - *dream*) and performance optimization. He/She should be able to translate the logic to code in negligible number of lines and perform analytics on the data-set. 	


**What are your hobbies, aside from coding? Tell us a little about yourself that isn't reflected in the rest of your application. What do you want to do with your life (if you have any idea)?**

Aside from coding my main hobby is to watch movies and listen to music. I also regularly take part in various technical fests, workshops and conferences that happens in various parts of the city. 
As engineers, I have always felt that our aim was to solve problems. I decided that I would
take a lead in this regard. Working together with a few peers from a different institution, we initiated a start-up under the name 'one100solutions'. We focus on developing software solutions for cafeterias to manage online orders and facilitate a smooth process of collecting the food ordered. Our product has been well received and implemented in few colleges in Bangalore.


**What else do you think we should have asked but didn't? Propose a question of your own and answer it here.**

Question : What makes me most happy?

Answer : When someone uses code written by me :)

##### **Bonus question:** One aim of the Ruby Science Foundation (SciRuby) is to increase diversity in open source science software development. How do we get more women interested in open source software development and science? How do we get more people from underrepresented groups involved?. 

Few techniques that I feel through which we can get more women interested in open source software are :
  - Provide merchandises and goodies such as T-shirts, wrist bands, bags etc. for fixing issues/bugs so that when they see other people using such goodies, would get inspired and try to earn the same.
  - Provide free tickets to conferences and workshops. There are numerous technical meet-ups that take place in many cities. Giving them free access is likely to increase their interest. 
  - Promote stories of successful women software entrepreneurs who can serve as role models.
  - Introduce referral programs via which people can encourage other women developers to contribute to open source. 
  - Have more women only coding events (eg. Rails Girls), hackathons and other technical events.  