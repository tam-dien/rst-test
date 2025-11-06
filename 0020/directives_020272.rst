.. file-id: 20272
.. generated: 2025-11-06T03:45:04.677560Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. code-block:: toml

    a = 1
b = 2
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_4.png
    :alt: figure
    :align: center
    :width: 480px
.. image:: /images/example_4.png
    :alt: icon
    :align: right
    :width: 240px
.. figure:: /images/fig_76.png
    :align: left
    :width: 120px

    Sample caption.

.. separator: 6

.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. code-block:: yaml

    key: value

.. separator: 3

.. image:: /images/example_1.png
    :alt: icon
    :align: center
    :width: 480px
.. figure:: /images/fig_96.png
    :align: center
    :width: 480px

    Performance case.

.. separator: 7

.. figure:: /images/fig_92.png
    :align: right
    :width: 50%

    Demo figure.

.. separator: 10

.. code-block:: bash

    echo hello
.. figure:: /images/fig_54.png
    :align: center
    :width: 50%

    Sample caption.
.. image:: /images/example_7.png
    :alt: example
    :align: center
    :width: 120px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_7.png
    :alt: example
    :align: left
    :width: 75%
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_19.png
    :align: center
    :width: 240px

    Sample caption.
.. figure:: /images/fig_24.png
    :align: right
    :width: 240px

    Performance case.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 10

.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_59.png
    :align: center
    :width: 240px

    Test only.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_8.png
    :alt: diagram
    :align: center
    :width: 480px
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: toml

    a = 1
b = 2
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 9

.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_7.png
    :alt: icon
    :align: left
    :width: 120px
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample
