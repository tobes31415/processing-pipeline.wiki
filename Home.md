Welcome to the processing-pipeline wiki!

This library allows you to express complex workflows using small steps and even to change the configuration of these workflows at run time.

Installation

    bower install processing-pipeline --save

Usage

    //pull in the library
    import * as PipelineFactory from 'processing-pipeline';
    
    ...
    
    //create the pipeline
    var pipeline = PipelineFactory.create();
    
    //define your processors
    pipeline.processors["custom-event"] = ["foo", "bar", "baz"];
    pipeline.processors["foo"] = function( model ) { ... }
    pipeline.processors["bar"] = function( model ) { ... }
    pipeline.processors["baz"] = function( model ) { ... }
    
    ...
    
    //Invoke the pipeline
    pipeline.process({apples:123}, "custom-event");

    //The processors and sub processors are executed in sequence, deep trees of processes are possible
    custom-event
        foo( {apples:123} )
        bar( {apples:123} )
        baz( {apples:123} )

Change Detection

    pipeline.processors["onlyWhenNeeded"] = { watches: ['myData'], runs: function(){ console.log ("ran the code"); } }

    pipeline.process({ myData: { valueA : 123, valueB: 456}, "onlyWhenNeeded");
    //ran the code

    pipeline.process({ myData: { valueA : 123, valueB: 456}, "onlyWhenNeeded");
    //...

    pipeline.process({ myData: { valueA : 123, valueB: 789}, "onlyWhenNeeded");
    //ran the code