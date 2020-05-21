[How To: Use Forge in my Application](#How-To:-Use-Forge-in-my-Application)

[TreeWalkerSession](#TreeWalkerSession)
* [GetCurrentTreeNode](#GetCurrentTreeNode)
* [WalkTree](#WalkTree)
* [Status](#Status)
* [CancelWalkTree](#CancelWalkTree)
* [VisitNode](#VisitNode)
* [EvaluateDynamicProperty](#EvaluateDynamicProperty)
* [GetActionsMapFromAssembly](#GetActionsMapFromAssembly)
* [GetLastTreeAction](#GetLastTreeAction)
* [GetLastActionResponse GetLastActionResponseAsync](#GetLastActionResponse-GetLastActionResponseAsync)
* [GetOutput GetOutputAsync](#GetOutput-GetOutputAsync)
* [public static strings](#public-static-strings)

[TreeWalkerParameters](#TreeWalkerParameters)
* [Guid SessionId](#Guid-SessionId)
* [string JsonSchema](#string-JsonSchema)
* [IForgeDictionary ForgeState](#IForgeDictionary-ForgeState)
* [ITreeWalkerCallbacks Callbacks](#ITreeWalkerCallbacks-Callbacks)
* [CancellationToken Token](#CancellationToken-Token)
* [object UserContext](#object-UserContext)
* [Assembly ForgeActionsAssembly](#Assembly-ForgeActionsAssembly)
* [ScriptCache](#ScriptCache)
* [Dependencies](#Dependencies)
* [ExternalExecutors](#ExternalExecutors)
* [InitializeSubroutineTree](#InitializeSubroutineTree)
* [Guid RootSessionId](#Guid-RootSessionId)
* [string TreeName](#string-TreeName)
* [object TreeInput](#object-TreeInput)

[ITreeWalkerCallbacks](#ITreeWalkerCallbacks)
* [BeforeVisitNode](#BeforeVisitNode)
* [AfterVisitNode](#AfterVisitNode)

[IForgeDictionary](#IForgeDictionary)
* [Get Set Remove](#Get-Set-Remove)
* [UpdateKeyPrefix](#UpdateKeyPrefix)
* [GetKeyPrefix](#GetKeyPrefix)

# How To: Use Forge in my Application
This page gives in-depth details of how to use Forge features in your application. It includes suggested use-cases with code samples, making it easy to copy/paste into your application and adapt it to your needs.

***
# TreeWalkerSession

## GetCurrentTreeNode

#### Description
Gets the current tree node being walked from the ForgeState. Inside of WalkTree, Forge will commit the CurrentTreeNode before the call to BeforeVisitNode.

#### Uses
* If your service rehydrates or fails over to a secondary, it is useful to restart your active TreeWalkerSessions where they left off. After re-initializing your TreeWalkerSession with a persisted-backed IForgeDictionary, you can GetCurrentTreeNode to pass in to your WalkTree method. If the session is starting for the first time and no CurrentTreeNode exists, then you can fallback to using the ForgeTree.RootTreeNodeKey by default.

* After completing a WalkTree, log the final visited TreeNode using GetCurrentTreeNode.

#### Code Samples
```cs
// Start walking at the persisted CurrentTreeNode if the session was previously active, otherwise use the defined starting node.
string currentTreeNode = await session.GetCurrentTreeNode() ?? forgeTrees[TreeWalkerSession.DefaultTreeName].RootTreeNodeKey;
result = await session.WalkTree(currentTreeNode);
```

## WalkTree

#### Description
Walks the ForgeTree schema starting at the given TreeNodeKey. Returns the string Status of the session. Exceptions are thrown if tree walker hit a timeout, was cancelled, or failed.

#### Uses
* After initializing your TreeWalkerSession, use this method to walk the tree. Wrap the call in a try/catch to catch any exceptions.
* You can catch exceptions your application expects and handle it. For example, you could add code to BeforeVisitNode callback that checks if a rate limit allows the tree walker to visit the TreeNode or not. If rate limit is hit, throw a RateLimitHitException to cause the tree walker session to become Failed and cancel out. In your application, catch the RateLimitHitException, and schedule a retry at a later time. More details [here](https://github.com/microsoft/Forge/wiki/How-To:-Extend-Forge-in-my-Application#RateLimiting).
* The native ForgeAction, SubroutineAction, uses WalkTree after getting the initialized TreeWalkerSession from the application.

#### Code Samples
```cs
try
{
    await treeWalkerSession.WalkTree(currentTreeNode);
}
catch (RateLimitHitException e)
{}
```
```cs
// Initialize TreeWalkerSession for this subroutine.
TreeWalkerSession subroutineSession = this.parameters.InitializeSubroutineTree(input, intermediates.SessionId, this.parameters);

// Update KeyPrefix of ForgeState for state persistence separation.
subroutineSession.Parameters.ForgeState.UpdateKeyPrefix(subroutineSession.Parameters.RootSessionId, subroutineSession.Parameters.SessionId);

// Walk tree starting at CurrentTreeNode if persisted, otherwise RootTreeNodeKey if given, otherwise "Root" as default.
string currentTreeNode = await subroutineSession.GetCurrentTreeNode() ?? subroutineSession.Schema.RootTreeNodeKey;

// WalkTree may throw exceptions. We let this happen to allow for possible retry handling.
await subroutineSession.WalkTree(currentTreeNode);
```

## Status

#### Description
The current status of the tree walker session.
* Initialized - Set in the TreeWalkerSession constructor.
* Running - Set at the start of WalkTree.
* RanToComplete - WalkTree completed without exceptions.
* CancelledBeforeExecution - Tree walker's CancellationToken was cancelled before calling WalkTree.
* Cancelled - Tree walker was cancelled during WalkTree. This could be by CancellationToken getting cancelled, TreeWalkerSession.CancelWalkTree getting called, or by an OperationCanceledException getting thrown.
* TimeoutOnAction - A TreeAction timeout was hit.
* TimeoutOnNode - A TreeNode timeout was hit.
* RanToCompletion_NoChildMatched - The last TreeNode visited had ChildSelectors but did not find any matches. No exception is thrown in this case, but a special Status is returned to signal this event occurred.
* Failed_EvaluateDynamicProperty - Exception was thrown while Forge was evaluating a dynamic property from the ForgeTree schema.
* Failed - Unhandled exception was thrown during WalkTree. 

#### Uses
* Grab the Status from your session.WalkTree and log it. If there is an exception during WalkTree, you can still grab the session.Status since tree walker updates the Status before throwing.

#### Code Samples
```cs
try
{
    await treeWalkerSession.WalkTree(currentTreeNode);
}
finally
{
    // On exception, TreeWalkerSession updates its Status property but does not return it since it throws.
    // Let's grab the Status if this happened.
    result = treeWalkerSession.Status;
}
```

## CancelWalkTree
#### Description
Cancels the WalkTree cancellation token source, which is a linked token source from the TreeWalkerParameters.Token.
Used to send cancellation signal to action tasks and to stop tree walker from visiting future nodes.
CancelWalkTree is called at the end of every WalkTree to ensure all Actions/Tasks see the triggered cancellation token.

#### Uses
CancelWalkTree could be exposed on a DebugAPI surface from your application in case something unexpected happens and you need to manually cancel a running tree walker session.

## VisitNode
#### Description
Visits a TreeNode in the ForgeTree, performing type-specific behavior as necessary. Returns the next child to visit. This method is called by WalkTree between BeforeVisitNode and AfterVisitNode.

#### Uses
* VisitNode is exposed publicly, but should not be used in the typical WalkTree scenario since it bypasses calls to CommitCurrentTreeNode, BeforeVisitNode, and AfterVisitNode.
* Calling VisitNode instead of WalkTree can be an option in some scenarios. I've seen teams use Forge as a state machine framework where each TreeNode represents a state in the state machine. In this scenario, you don't want to WalkTree, but instead call VisitNode individually.

## EvaluateDynamicProperty
## GetActionsMapFromAssembly
## GetLastTreeAction
## GetLastActionResponse GetLastActionResponseAsync
## GetOutput GetOutputAsync
## public static strings

***
# TreeWalkerParameters

## Guid SessionId
## string JsonSchema
## IForgeDictionary ForgeState
## ITreeWalkerCallbacks Callbacks
## CancellationToken Token
## object UserContext
## Assembly ForgeActionsAssembly
## ScriptCache
## Dependencies
## ExternalExecutors
## InitializeSubroutineTree
## Guid RootSessionId
## string TreeName
## object TreeInput

***
# ITreeWalkerCallbacks

## BeforeVisitNode
## AfterVisitNode

***
# IForgeDictionary

## Get Set Remove
## UpdateKeyPrefix
## GetKeyPrefix