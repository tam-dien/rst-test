.. file-id: 3109
.. generated: 2025-11-06T03:45:01.551261Z

Directive Stress Suite
======================

.. figure:: /images/fig_30.png
    :align: right
    :width: 50%

    Caption with :code:`inline`.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_1.png
    :alt: diagram
    :align: left
    :width: 120px
.. code-block:: python
print('no indent under code-block')
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 480px
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. figure:: /images/fig_99.png
    :align: right
    :width: 75%

    Caption with :code:`inline`.
.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. code-block:: json

    { "k": "v" }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 2

.. note::

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: json

    { "k": "v" }

.. separator: 10

.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. code-block:: bash

    echo hello

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 3

.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python

    print('hello')

.. separator: 9

.. note::

    Duis sagittis ipsum. Praesent mauris.

.. separator: 1

.. figure:: /images/fig_28.png
    :align: left
    :width: 120px

    Performance case.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 480px

.. separator: 10

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 3

.. figure:: /images/fig_80.png
    :align: right
    :width: 120px

    Test only.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_92.png
    :align: center
    :width: 50%

    Sample caption.
.. code-block:: toml

    a = 1
b = 2

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
