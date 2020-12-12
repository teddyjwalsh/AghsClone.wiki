This page is intended to log crashes of AghsClone in order to track what problems are consistently coming up.

2020-12-11
File: Actor.cpp, Line: 2824
`
UActorComponent* AActor::GetComponentByClass(TSubclassOf<UActorComponent> ComponentClass) const
{
->	return FindComponentByClass(ComponentClass);
}
`

Exception thrown: read access violation.
**this** was nullptr. occurred