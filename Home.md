Welcome to the processing-pipeline wiki!

This library allows you to express complex workflows using small steps and even to change the configuration of these workflows at run time.

Installation

    bower install processing-pipeline --save

Usage

    import * as PipelineFactory from 'processing-pipeline';
    
    ...
    
    var pipeline = PipelineFactory.create();
    pipeline.processors["custom-event"] = ["foo", "bar", "baz"];
    pipeline.processors["foo"] = function( model ) { ... }
    pipeline.processors["bar"] = function( model ) { ... }
    pipeline.processors["baz"] = function( model ) { ... }
    
    ...
    
    pipeline.process({apples:123}, "custom-event");
