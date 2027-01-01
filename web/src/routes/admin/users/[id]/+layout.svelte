<script lang="ts">
  import AdminCard from '#lib/components/AdminCard.svelte';
  import CalendarHeatmap from '#lib/components/CalendarHeatmap.svelte';
  import OnEvents from '#lib/components/OnEvents.svelte';
  import AdminPageLayout from '#lib/components/layouts/AdminPageLayout.svelte';
  import ServerStatisticsCard from '#lib/components/server-statistics/ServerStatisticsCard.svelte';
  import UserAvatar from '#lib/components/shared-components/UserAvatar.svelte';
  import DeviceCard from '#lib/components/user-settings-page/DeviceCard.svelte';
  import Skeleton from '#lib/elements/Skeleton.svelte';
  import ClusterGroupAdminAddModal from '#lib/modals/ClusterGroupAdminAddModal.svelte';
  import ShareAllowlistAddModal from '#lib/modals/ShareAllowlistAddModal.svelte';
  import { createPreloadedQuery, createQuery, queryClient } from '#lib/queries/client.ts';
  import { QueryKeys } from '#lib/queries/query-keys.ts';
  import {
    getUserAdminQuery,
    getUserCalendarHeatmapAdminQuery,
    getUserClusterGroupMembersAdminQuery,
    getUserPreferencesAdminQuery,
    getUserSessionsAdminQuery,
    getUserShareAllowlistAdminQuery,
    getUserStatisticsAdminQuery,
  } from '#lib/queries/user-admin.query.ts';
  import { Route } from '#lib/route.ts';
  import { getUserAdminActions } from '#lib/services/user-admin.service.ts';
  import { locale } from '#lib/stores/preferences.store.ts';
  import { createDateFormatter, findLocale } from '#lib/utils.ts';
  import { getBytesWithUnit } from '#lib/utils/byte-units.ts';
  import { handleError } from '#lib/utils/handle-error.ts';
  import {
    addUserClusterGroupMemberAdmin,
    removeUserClusterGroupMemberAdmin,
    updateUserShareAllowlistAdmin,
    type UserResponseDto,
  } from '@immich/sdk';
  import {
    Alert,
    Badge,
    CardTitle,
    Code,
    CommandPaletteDefaultProvider,
    Container,
    Heading,
    Icon,
    IconButton,
    MenuItemType,
    Meter,
    Stack,
    Text,
    getByteUnitString,
    modalManager,
    toastManager,
    type ActionItem,
  } from '@immich/ui';
  import {
    mdiAccountCheckOutline,
    mdiAccountOutline,
    mdiCameraIris,
    mdiChartPie,
    mdiChartPieOutline,
    mdiCheckCircle,
    mdiCloudUploadOutline,
    mdiDevices,
    mdiFaceRecognition,
    mdiFeatureSearchOutline,
    mdiPlayCircle,
    mdiPlusBoxOutline,
    mdiTrashCanOutline,
  } from '@mdi/js';
  import { t } from 'svelte-i18n';
  import { goto } from '$app/navigation';
  import type { LayoutProps } from './$types';
  import FeatureSetting from './FeatureSetting.svelte';

  const { children, params }: LayoutProps = $props();

  const queries = {
    user: createPreloadedQuery(() => getUserAdminQuery(params.id)),
    preferences: createQuery(() => getUserPreferencesAdminQuery(params.id)),
    statistics: createQuery(() => getUserStatisticsAdminQuery(params.id)),
    sessions: createQuery(() => getUserSessionsAdminQuery(params.id)),
    heatmap: createQuery(() => getUserCalendarHeatmapAdminQuery(params.id)),
    shareAllowlist: createQuery(() => getUserShareAllowlistAdminQuery(params.id)),
    clusterGroupMembers: createQuery(() => getUserClusterGroupMembersAdminQuery(params.id)),
  };

  const user = $derived(queries.user.data);
  const userPreferences = $derived(queries.preferences.data);
  const userStatistics = $derived(queries.statistics.data);
  const userSessions = $derived(queries.sessions.data ?? []);
  const heatmap = $derived(queries.heatmap.data);
  const allowedUsers = $derived(queries.shareAllowlist.data?.allowedUsers ?? []);
  const members = $derived(queries.clusterGroupMembers.data?.members ?? []);
  const usedBytes = $derived(user.quotaUsageInBytes ?? 0);
  const availableBytes = $derived(user.quotaSizeInBytes ?? 0);
  const TiB = 1024 ** 4;
  const [statsUsage, statsUsageUnit] = $derived(getBytesWithUnit(usedBytes, usedBytes > TiB ? 2 : 0));

  let editedLocale = $derived(findLocale($locale).code);
  let createAtDate = $derived(new Date(user.createdAt));
  let updatedAtDate = $derived(new Date(user.updatedAt));
  let userCreatedAtDateAndTime = $derived(createDateFormatter(editedLocale).formatDateTime(createAtDate));
  let userUpdatedAtDateAndTime = $derived(createDateFormatter(editedLocale).formatDateTime(updatedAtDate));

  const storageUsageThresholds = [
    { from: 0.8, className: 'bg-warning' },
    { from: 0.95, className: 'bg-danger' },
  ];

  const { ResetPassword, ResetPinCode, Update, Delete, Restore } = $derived(getUserAdminActions($t, user));

  const onUserAdminDeleted = async ({ id }: { id: string }) => {
    if (id === user.id) {
      await goto(Route.users());
    }
  };
  const saveShareAllowlist = async (allowedUserIds: string[]) => {
    try {
      await updateUserShareAllowlistAdmin({
        id: user.id,
        userShareAllowlistUpdateDto: { allowedUserIds },
      });
      await queryClient.invalidateQueries({ queryKey: QueryKeys.adminUserShareAllowlist({ id: user.id }) });
      toastManager.primary($t('admin.share_allowlist_updated'));
    } catch (error) {
      handleError(error, $t('errors.unable_to_update_share_allowlist'));
    }
  };

  const addAllowedUsers = async (usersToAdd: UserResponseDto[]) => {
    const allowedUserIds = [...allowedUsers.map(({ id }) => id), ...usersToAdd.map(({ id }) => id)];
    await saveShareAllowlist(allowedUserIds);
  };

  const removeAllowedUser = async (userToRemove: UserResponseDto) => {
    const allowedUserIds = allowedUsers.filter(({ id }) => id !== userToRemove.id).map(({ id }) => id);
    await saveShareAllowlist(allowedUserIds);
  };

  const AddAllowedUser: ActionItem = $derived({
    icon: mdiPlusBoxOutline,
    title: $t('add'),
    onAction: async () => {
      const excludedUserIds = [user.id, ...allowedUsers.map(({ id }) => id)];
      const usersToAdd = await modalManager.show(ShareAllowlistAddModal, { excludedUserIds });
      if (usersToAdd && usersToAdd.length > 0) {
        await addAllowedUsers(usersToAdd);
      }
    },
  });

  const addClusterGroupMember = async (userToAdd: UserResponseDto) => {
    try {
      await addUserClusterGroupMemberAdmin({
        id: user.id,
        clusterGroupAdminAddMemberDto: { userId: userToAdd.id },
      });
      await queryClient.invalidateQueries({ queryKey: QueryKeys.adminUserClusterGroupMembers({ id: user.id }) });
      toastManager.primary($t('admin.cluster_group_member_added'));
    } catch (error) {
      handleError(error, $t('errors.unable_to_update_cluster_group'));
    }
  };

  const removeClusterGroupMember = async (memberToRemove: UserResponseDto) => {
    try {
      await removeUserClusterGroupMemberAdmin({ id: user.id, memberId: memberToRemove.id });
      await queryClient.invalidateQueries({ queryKey: QueryKeys.adminUserClusterGroupMembers({ id: user.id }) });
      toastManager.primary($t('admin.cluster_group_member_removed'));
    } catch (error) {
      handleError(error, $t('errors.unable_to_update_cluster_group'));
    }
  };

  const AddClusterGroupMember: ActionItem = $derived({
    icon: mdiPlusBoxOutline,
    title: $t('add'),
    onAction: async () => {
      const excludedUserIds = members.map(({ id }) => id);
      const userToAdd = await modalManager.show(ClusterGroupAdminAddModal, { excludedUserIds });
      if (userToAdd) {
        await addClusterGroupMember(userToAdd);
      }
    },
  });
</script>

<OnEvents {onUserAdminDeleted} />

<CommandPaletteDefaultProvider name={$t('user')} actions={[ResetPassword, ResetPinCode, Update, Delete, Restore]} />

<AdminPageLayout
  breadcrumbs={[{ title: $t('admin.user_management'), href: Route.users() }, { title: user.name ?? '' }]}
  actions={[ResetPassword, ResetPinCode, Update, Restore, MenuItemType.Divider, Delete]}
>
  <div>
    <Container size="large" center>
      {#if user.deletedAt}
        <Alert color="danger" class="my-4" title={$t('user_has_been_deleted')} icon={mdiTrashCanOutline} />
      {/if}

      <div class="grid w-full grid-cols-1 gap-4 lg:grid-cols-2">
        <div class="col-span-full my-4 flex flex-col gap-4">
          <div class="flex items-center gap-4">
            <UserAvatar {user} size="md" />
            <Heading tag="h1" size="large">{user.name}</Heading>
          </div>
          {#if user.isAdmin}
            <div>
              <Badge color="primary" size="small">{$t('admin.admin_user')}</Badge>
            </div>
          {/if}
        </div>
        <div class="col-span-full">
          <div class="flex w-full flex-col gap-4 lg:flex-row">
            <ServerStatisticsCard icon={mdiCameraIris} title={$t('photos')} value={userStatistics?.images} />
            <ServerStatisticsCard icon={mdiPlayCircle} title={$t('videos')} value={userStatistics?.videos} />
            <ServerStatisticsCard icon={mdiChartPie} title={$t('storage')} value={statsUsage} unit={statsUsageUnit} />
          </div>
        </div>

        <AdminCard icon={mdiAccountOutline} title={$t('profile')}>
          <Stack gap={2}>
            <div>
              <Heading tag="h3" size="tiny">{$t('name')}</Heading>
              <Text>{user.name}</Text>
            </div>
            <div>
              <Heading tag="h3" size="tiny">{$t('email')}</Heading>
              <Text>{user.email}</Text>
            </div>
            <div>
              <Heading tag="h3" size="tiny">{$t('created_at')}</Heading>
              <Text>{userCreatedAtDateAndTime}</Text>
            </div>
            <div>
              <Heading tag="h3" size="tiny">{$t('updated_at')}</Heading>
              <Text>{userUpdatedAtDateAndTime}</Text>
            </div>
            <div>
              <Heading tag="h3" size="tiny">{$t('id')}</Heading>
              <Code>{user.id}</Code>
            </div>
          </Stack>
        </AdminCard>

        <AdminCard icon={mdiFeatureSearchOutline} title={$t('features')}>
          <Stack gap={3}>
            {#if userPreferences}
              <FeatureSetting title={$t('email_notifications')} state={userPreferences.emailNotifications.enabled} />
              <FeatureSetting title={$t('folders')} state={userPreferences.folders.enabled} />
              <FeatureSetting title={$t('memories')} state={userPreferences.memories.enabled} />
              <FeatureSetting title={$t('people')} state={userPreferences.people.enabled} />
              <FeatureSetting title={$t('rating')} state={userPreferences.ratings.enabled} />
              <FeatureSetting title={$t('shared_links')} state={userPreferences.sharedLinks.enabled} />
              <FeatureSetting title={$t('show_supporter_badge')} state={userPreferences.purchase.showSupportBadge} />
              <FeatureSetting title={$t('tags')} state={userPreferences.tags.enabled} />
              <FeatureSetting title={$t('gcast_enabled')} state={userPreferences.cast.gCastEnabled} />
            {/if}
          </Stack>
        </AdminCard>

        <AdminCard icon={mdiChartPieOutline} title={$t('storage_quota')}>
          {#if user.quotaSizeInBytes !== null && user.quotaSizeInBytes >= 0}
            <Meter
              size="small"
              class="bg-gray-200 dark:bg-gray-700"
              containerClass="p-4 gap-4 bg-gray-100 dark:bg-gray-800 rounded-lg leading-6"
              label={$t('storage')}
              valueLabel={$t('storage_usage', {
                values: {
                  used: getByteUnitString(usedBytes, $locale, 2),
                  available: getByteUnitString(availableBytes, $locale, 2),
                },
              })}
              value={usedBytes / availableBytes}
              thresholds={storageUsageThresholds}
            />
          {:else}
            <Text class="flex items-center gap-1">
              <Icon icon={mdiCheckCircle} size="1.25rem" class="text-success" />
              {$t('unlimited')}
            </Text>
          {/if}
        </AdminCard>

        <AdminCard icon={mdiDevices} title={$t('authorized_devices')}>
          <Stack gap={3}>
            {#each userSessions as session (session.id)}
              <DeviceCard {session} />
            {:else}
              <span class="text-dark">{$t('no_devices')}</span>
            {/each}
          </Stack>
        </AdminCard>

        <AdminCard icon={mdiAccountCheckOutline} title={$t('admin.share_allowlist')} headerAction={AddAllowedUser}>
          <Stack gap={3}>
            <Text size="tiny" color="muted">{$t('admin.share_allowlist_description')}</Text>
            {#each allowedUsers as allowedUser (allowedUser.id)}
              <div class="flex w-full items-center justify-between gap-2">
                <div class="flex items-center gap-2">
                  <UserAvatar user={allowedUser} size="sm" />
                  <Text size="small">{allowedUser.name}</Text>
                </div>
                <IconButton
                  color="danger"
                  variant="ghost"
                  shape="round"
                  icon={mdiTrashCanOutline}
                  aria-label={$t('remove')}
                  size="small"
                  onclick={() => removeAllowedUser(allowedUser)}
                />
              </div>
            {:else}
              <span class="text-dark">{$t('admin.share_allowlist_not_active')}</span>
            {/each}
          </Stack>
        </AdminCard>

        <AdminCard icon={mdiFaceRecognition} title={$t('admin.cluster_group')} headerAction={AddClusterGroupMember}>
          <Stack gap={3}>
            <Text size="tiny" color="muted">{$t('admin.cluster_group_description')}</Text>
            {#each members.filter((member) => member.id !== user.id) as member (member.id)}
              <div class="flex w-full items-center justify-between gap-2">
                <div class="flex items-center gap-2">
                  <UserAvatar user={member} size="sm" />
                  <Text size="small">{member.name}</Text>
                </div>
                <IconButton
                  color="danger"
                  variant="ghost"
                  shape="round"
                  icon={mdiTrashCanOutline}
                  aria-label={$t('remove')}
                  size="small"
                  onclick={() => removeClusterGroupMember(member)}
                />
              </div>
            {:else}
              <span class="text-dark">{$t('admin.cluster_group_alone')}</span>
            {/each}
          </Stack>
        </AdminCard>

        <div class="col-span-full px-4 py-2">
          <div class="flex gap-2 text-primary">
            <Icon icon={mdiCloudUploadOutline} size="1.5rem" />
            <CardTitle>{$t('uploads')}</CardTitle>
          </div>
          {#if heatmap}
            <CalendarHeatmap
              data={heatmap}
              itemLabel={(item) => $t('upload_day_count', { values: item })}
              totalLabel={(count) => $t('uploads_count', { values: { count } })}
            />
          {:else}
            <Skeleton height={80} class="mt-2 rounded-lg" />
          {/if}
        </div>
        <!-- </AdminCard> -->
      </div>

      {@render children?.()}
    </Container>
  </div>
</AdminPageLayout>
