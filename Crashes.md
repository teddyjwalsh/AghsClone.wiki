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


2020-12-12
File: AghsClonePlayerController.h, Line: 203
`
			if (!CharacterSelectWidget->IsPendingKillOrUnreachable())
			{
->				if (CharacterSelectWidget->GridIsHovered())
				{
					hud_clicked = true;
				}
`
Exception thrown at 0xFFFFFFFFFFFFFFFF in UE4Editor-Win64-DebugGame.exe: 0xC0000005: Access violation executing location 0xFFFFFFFFFFFFFFFF. occurred