## Prerequisites

- Angular project
- Firebase account


Let's start by creating our authentication service

Run the command `ng g service auth/auth`

This will generate `auth.service.ts` file inside a directory named `auth`

```ts
import { Injectable, Optional } from '@angular/core';
import { Auth, User, UserCredential, authState, signOut, signInWithEmailAndPassword, createUserWithEmailAndPassword } from '@angular/fire/auth';
import { Observable } from 'rxjs';

@Injectable({
  providedIn: 'root'
})
export class AuthService {

  readonly user: Observable<User | null>;

  constructor(@Optional() private auth: Auth) {
    this.user = authState(this.auth);
  }

  async login(email: string, password: string): Promise<UserCredential> {
    return await signInWithEmailAndPassword(this.auth, email, password);
  }

  async logout(): Promise<void> {
    return await signOut(this.auth);
  }

  async register({ email, password }: AuthForm): Promise<UserCredential> {
    return await createUserWithEmailAndPassword(this.auth, email, password);
  }
}

```

A question may popup whether to use Observables or Promises, it really depends on the use case

- Observables are more flexible.
- Promises is just simpler and easier to read.

For the authentication, let's use Promises

 let's wrap our Firebase promises into observables.

Let's create a simple guard for our secured route

`ng g guard AuthGuard`

After we created `auth.guard.ts`, we need to use our **AuthService** we created earlier

```ts
import { Injectable } from '@angular/core';
import { CanActivate } from '@angular/router';
import { Observable } from 'rxjs';
import { take } from 'rxjs/operators';

import { AuthService } from './auth.service';

@Injectable({
  providedIn: 'root'
})
export class AdminGuard implements CanActivate {

  constructor(private auth: AuthService) {
  }

  canActivate(): Observable<boolean> {
    // Return user logged in state
    return this.auth.loggedIn.pipe(
      take(1),
   
    );
  }
}
```

 > **Note:** we needed to pipe `auth.loggedIn` stream with `take(1)` because the `canActivate` function is expecting the stream to "complete" in order to work.

### Misc

Add a login dialog when user is authenticated.

```ts
import { Injectable } from '@angular/core';
import { CanActivate } from '@angular/router';
import { Store } from '@ngxs/store';
import { Observable } from 'rxjs';

import { AuthState } from '../store/auth';
import { DialogService } from '../dialog/dialog.service';

@Injectable({
  providedIn: 'root'
})
export class AuthGuard implements CanActivate {

  constructor(private store: Store, private dialog: DialogService) {
  }

  canActivate(): Observable<boolean> | boolean {
    // Check if user is already logged in
    if (this.store.selectSnapshot(AuthState.loggedIn)) {
      return true;
    }
    // Otherwise open the login pop up
    return this.dialog.openLoginPopUp();
  }
}
```

Now let's use our AdminGuard to secure our admin route

```ts
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { AuthGuard } from './auth/auth.guard';

const appRoutes: Routes = [
  {
    path: 'home',
    loadChildren: () => import('./home/home.module').then(m => m.HomeModule),
  },
  {
    path: 'admin',
    loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule),
    canActivate: [AuthGuard]
  },
  {
    path: '',
    redirectTo: 'home',
    pathMatch: 'full'
  }
];

@NgModule({
  imports: [
    RouterModule.forRoot(appRoutes)
  ],
  exports: [
    RouterModule
  ]
})

export class AppRoutingModule {
}
```