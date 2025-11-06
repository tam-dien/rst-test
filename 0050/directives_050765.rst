.. file-id: 50765
.. generated: 2025-11-06T03:45:10.253832Z

Directive Stress Suite
======================

.. code-block:: yaml

    key: value
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: yaml

    key: value
.. code-block:: bash

    echo hello
.. image:: /images/example_6.png
    :alt: diagram
    :align: left
    :width: 240px

.. separator: 6

.. code-block:: toml

    a = 1
b = 2
.. code-block:: python
print('no indent under code-block')
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.

.. separator: 8

.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 8

.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 480px
.. code-block:: bash

    echo hello
.. figure:: /images/fig_70.png
    :align: right
    :width: 50%

    Demo figure.
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 120px
.. figure:: /images/fig_22.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.
.. figure:: /images/fig_79.png
    :align: left
    :width: 120px

    Caption with *emphasis*.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_67.png
    :align: right
    :width: 75%

    Test only.
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python
print('no indent under code-block')

.. separator: 9

.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_68.png
    :align: left
    :width: 50%

    Caption with *emphasis*.
.. figure:: /images/fig_78.png
    :align: left
    :width: 240px

    Sample caption.

.. separator: 7

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_97.png
    :align: right
    :width: 120px

    Caption with *emphasis*.
.. figure:: /images/fig_96.png
    :align: center
    :width: 75%

    Sample caption.
.. code-block:: python
print('no indent under code-block')
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: yaml

    key: value

.. separator: 9

.. image:: /images/example_2.png
    :alt: diagram
    :align: left
    :width: 480px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_72.png
    :align: left
    :width: 120px

    Performance case.
.. admonition:: FYI

