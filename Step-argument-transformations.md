If you want to keep it really short you can use the step transformations that comes with SpecFlow.Assist.Dynamic. A step argument transformation is a way to get typed object for a certain pattern in a Given/When/Then-attribute - see the SpecFlow feature that describes how Step Argument Transformation are used (https://github.com/techtalk/SpecFlow/blob/master/Tests/FeatureTests/StepArgumentTransfomation/StepArgumentTransformation.feature)  

In SpecFlow.Assist.Dynamic three transformations comes out of the box; from SpecFlow Table to dynamic instance,  from SpecFlow Table to List<dynamic> and transformation from SpecFlow Table to IEnumerable<dynamic>.  

To use these add the following to your app.config-file (under the <specFlow>-node):

    <stepAssemblies>
        <stepAssembly assembly="SpecFlow.Assist.Dynamic" /> 
    </stepAssemblies>
