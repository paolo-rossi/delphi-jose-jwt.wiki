# Creating a JWT

```delphi
procedure TfrmSimple.CreateJWT;
var
  LToken: TJWT;
begin
  // Create a JWT Object (standard claims)
  LToken := TJWT.Create;
  try
    // Token claims
    LToken.Claims.IssuedAt := Now;
    LToken.Claims.Expiration := Now + 1;
    LToken.Claims.Issuer := 'Delphi JOSE Library';

    // Signing and Compact format creation
    memoCompact.Lines.Add(TJOSE.SHA256CompactToken('secret', LToken));

    // Header and Claims JSON representation
    memoJSON.Lines.Add(LToken.Header.JSON.ToJSON);
    memoJSON.Lines.Add(LToken.Claims.JSON.ToJSON);
  finally
    LToken.Free;
  end;
end;

```